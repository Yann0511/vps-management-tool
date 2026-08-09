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
