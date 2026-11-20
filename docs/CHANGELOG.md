# Changelog

## Phase 1 — Bootstrap Ansible + accès de secours
- Structure initiale du dépôt créée.
- `ansible.cfg` et `inventory/hosts.ini` configurés (remote_user=root temporaire,
  sera changé en Phase 2 après création des comptes nominatifs).
- Clé SSH dédiée générée sur le poste de contrôle (WSL Debian).
- Accès de secours OVH (mode rescue / KVM) vérifié disponible dans le manager.
- **Découverte importante** : sur cette gamme de VPS OVH (`vps-XXXXXXX.vps.ovh.net`),
  la connexion SSH root est désactivée par défaut. Le compte de connexion initial
  réel est `debian` (avec droits sudo), pas `root`. C'est ce qui expliquait les
  échecs `Permission denied (publickey)` répétés lors des tentatives en `root@`.
  → `ansible.cfg` et `inventory/hosts.ini` mis à jour pour utiliser `debian` +
  `become=true`. À reproduire sur tout futur VPS OVH de cette gamme : ne pas
  chercher à se connecter en root, chercher directement l'utilisateur sudo par défaut.
- Statut : **validé** — `ansible all -m ping` → `pong`, `ansible all -m command -a "whoami" -b` → `root`.

## Phase 2 — Utilisateurs, groupes, clés SSH
- Rôle Ansible `users` créé et exécuté avec succès (`failed=0`).
- Groupes créés : `admin`, `dev-restricted`, `docker`, `systemd-journal`.
- Comptes créés : `yann` (admin), `precieux` (dev-restricted), `jean` (dev-restricted).
- Clé SSH déployée pour `yann` uniquement — connexion par clé confirmée.
- `precieux` et `jean` : comptes créés mais **sans clé** (placeholders en attente
  de leurs fichiers `.pub`). Ne pas verrouiller `debian` tant que ces deux
  comptes ne sont pas confirmés fonctionnels.
- Mot de passe sudo local à définir manuellement pour chaque nouveau compte
  (`sudo passwd <user>`, via le compte `debian` encore actif) — un compte
  fraîchement créé par Ansible n'a pas de mot de passe, donc `sudo` échoue
  tant que ce n'est pas fait.
- Statut : **partiellement validé** — `yann` opérationnel, `precieux`/`jean`
  en attente de clés publiques.

## Phase 9 — CI/CD (validée, dev opérationnel de bout en bout)
- Pipeline complet fonctionnel : build (PHP-FPM 8.3 + Nginx séparés, assets
  Vite compilés dans les deux images) -> push GHCR -> déploiement SSH
  (connexion unique, contenu base64) -> migrations.
- Corrections notables en cours de route :
  - PHP 8.1 -> 8.3 (8.1 EOL depuis dec 2025)
  - Assets front-end (Vite/npm ci) intégrés au build Docker (manquaient initialement)
  - TrustProxies : proxies='*' + en-têtes X-Forwarded combinés (Traefik en
    HTTP interne faisait générer des URLs http:// par Laravel -> mixed content)
  - Healthcheck MySQL + depends_on condition service_healthy
  - Transfert docker-compose.yml en base64 (robuste aux problèmes de fichier)
  - Une seule connexion SSH par déploiement (limite ufw 22/tcp)
  - Authentification GHCR (token classique read:packages) sur ci-deploy et yann
  - deploy-prod en workflow_dispatch manuel ("Required reviewers" indisponible
    sur dépôt privé Free)
- Confirmé : mysql/redis ne sont jamais recréés par un déploiement dev
  (image fixe, volume persistant) - seules les migrations nouvelles s'appliquent,
  aucune perte de données en usage normal.
- Statut : **dev opérationnel de bout en bout, y compris rendu CSS/JS correct**.
  Prod prête (deploy-prod.yml), pas encore testée en réel.

## Phase 9 — Premier déploiement production réussi
- deploy-prod.yml exécuté avec succès sur mastermanager.jyptech.io.
- Fix supplémentaire : /opt/backups appartient désormais à ci-deploy
  (rôle ci_deploy, ajouté après échec "Permission denied" au premier essai).
- Piège identifié pour la doc : bien copier UNIQUEMENT la valeur du tag
  d'image (ex: production-<sha>), pas la ligne brute "image_tag=..."
  affichée dans les logs du job build.
- Statut : **dev ET prod opérationnels de bout en bout**.

## Phase 14 — Sauvegardes applicatives (validée)
- restic installé, planifié quotidiennement à 3h30 (cron).
- Sauvegarde chiffrée (mot de passe restic dédié, jamais transmis à
  Backblaze) de mastermanager-prod : dump MySQL + fichiers applicatifs
  (storage/app), envoyée vers Backblaze B2 (bucket privé dédié
  jyptech-backups-mastermanager, hébergeur distinct d'OVH).
- Clé Backblaze scopée uniquement à ce bucket (Read and Write, sans accès
  à la liste des autres buckets).
- Rotation : 7 sauvegardes quotidiennes / 4 hebdomadaires / 6 mensuelles
  conservées, le reste automatiquement purgé (forget --prune).
- Secrets (clé Backblaze + mot de passe de chiffrement restic) déposés
  manuellement dans /etc/restic/mastermanager-prod.env (mode 600, root
  uniquement) — jamais commités, jamais gérés par Ansible.
- Premier test manuel réussi : sauvegarde effectuée, snapshot confirmé
  visible via `restic snapshots`.
- Point d'amélioration futur (non bloquant) : le script est actuellement
  spécifique à mastermanager-prod ; à généraliser via la liste `projects`
  quand un deuxième projet aura besoin de sauvegardes.
- Statut : **validé**.

## Phase 13 — Monitoring (validée)
- Netdata déployé (network_mode host) : supervision temps réel du serveur
  et de chaque conteneur Docker. Jamais exposé publiquement (port 19999
  non ouvert dans ufw) — accès exclusivement via tunnel SSH.
- Uptime Kuma déployé (status.jyptech.io, via Traefik/HTTPS) : supervision
  externe + alertes, authentification propre à l'application.
- Confirmé fonctionnel : ~5100 métriques collectées, dashboard accessible
  sans compte Netdata Cloud (option "Skip and use anonymously").
- Statut : **validé**.

## Onboarding Jean — finalisé
- Clé SSH réelle déployée (groupe dev-restricted, comme Précieux).
- Mot de passe temporaire défini + expiration forcée (chage -d 0).
- Accès GitHub : Jean ajouté comme Owner de jyptech-solutions (même
  niveau que Yann et Précieux — décision assumée, pas le minimum
  théorique mais choix délibéré de l'équipe).
- Équipe : yann, précieux, jean tous opérationnels sur VPS + GitHub.

## Phase 15 — Tests de sécurité (validée)
- Scan externe (nmap) : seuls 22/80/443 ouverts, confirmé depuis l'extérieur.
- MySQL, Redis, Netdata (3306, 6379, 33060, 19999) : filtered, injoignables
  depuis internet malgré leur présence dans `docker ps` (non publiés vers
  l'hôte — accès réseau Docker interne uniquement).
- Audit interne (playbook 15_security_audit.yml, lecture seule) :
  SSH, sudoers, comptes, ufw, fail2ban, auditd, permissions secrets —
  tous conformes.
- **Faille réelle trouvée et corrigée** : /etc/sudoers.d/90-cloud-init-users
  donnait à "debian" un sudo complet SANS MOT DE PASSE (résidu du
  provisioning initial OVH, jamais nettoyé depuis la Phase 3). Supprimé.
  Compte "debian" également verrouillé (usermod -L), en plus du blocage
  SSH (AllowGroups) déjà actif depuis la Phase 3 — désormais neutralisé
  sur 3 couches indépendantes (SSH, mot de passe, sudo).
- Leçon retenue : toujours inspecter le CONTENU des fichiers
  sudoers.d/cron/etc. générés automatiquement par le provisioning initial
  d'un hébergeur, pas seulement leur présence — un fichier "généré
  automatiquement" n'est pas synonyme de "sans danger".
- Statut : **validé**.

## Mastermanager v2 sur dev — sauvegardes (14/11/2026)
- Rôle `backup` revu pour la v2 (PostgreSQL) : un seul script
  `/usr/local/sbin/backup-mastermanager.sh <environnement> <rotation>`
  (`pg_dump` au format custom, `storage/app`, copie du `.env` pour garder
  `APP_KEY` et `IDENTIFIANTS_CLE`), une tâche planifiée par environnement
  de `backup_environnements` (`roles/backup/defaults/main.yml`).
- Activé pour **dev** dès la recette (03h15, 7 sauvegardes quotidiennes),
  pour essayer une restauration avant la production ; `prod` s'ajoute en
  phase 14 de mastermanager.
- Ancien script et tâche de la v1 (`mysqldump`, pile prod arrêtée) retirés.
- Secrets : `/etc/restic/mastermanager-dev.env`, même dépôt restic et même
  mot de passe que la prod (copie de `mastermanager-prod.env`), tag
  `mastermanager-dev`.
- Runbook `Restauration-sauvegarde.md` réécrit (`pg_restore`, clés).
- Statut : **à valider** (première sauvegarde et restauration à blanc sur dev).
