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

## Phase 6 — Docker Engine + réseaux isolés par projet
- Docker Engine installé depuis le dépôt officiel (v29.7.1) avec les plugins
  buildx et compose.
- daemon.json configuré : logs bornés (10m x 3 fichiers), live-restore activé.
- Réseaux Docker créés : traefik-public (partagé, prêt pour la Phase 7),
  lnb-dev-internal et lnb-prod-internal (internal, aucun accès Internet direct).
- Déclaration des projets externalisée dans inventory/group_vars/vps.yml
  (variable "projects"), réutilisable pour de futurs projets sans toucher au rôle.
- Vérifié : `docker run --rm hello-world` fonctionne de bout en bout.
- Statut : **validé**.

## Décision d'architecture : Edge Network Firewall OVH abandonné
- Diagnostic approfondi (tcpdump, conntrack, tests d'isolation ufw/OVH) :
  l'Edge Network Firewall OVH bloque tout trafic RETOUR de connexions
  sortantes dès qu'il est actif, quelles que soient les règles définies,
  car il ne trace pas les sessions TCP (confirmé par la doc OVH elle-même).
  Incompatible avec un serveur ayant besoin de connexions sortantes
  normales (apt, Docker Hub, Let's Encrypt).
- Décision : Edge Network Firewall désactivé définitivement. La protection
  réseau repose entièrement sur ufw + fail2ban (stateful, déjà validés
  en Phase 4), qui gèrent correctement cette distinction.

## Phase 7 — Traefik + DNS + TLS
- DNS configuré chez PlanetHoster (zone trouvée via Domaines > Gestions de
  domaines > clic sur le nom de domaine, pas via Hébergement).
- Projet renommé lnb -> mastermanager (nom de produit, cohérent avec les
  entités "Masters" du modèle métier).
- Rôle traefik déployé : image v3.6 (v3.3 incompatible avec Docker Engine 29,
  bug connu client API 1.24 vs minimum requis 1.40).
- Bug résolu : Edge Network Firewall OVH cassait tout trafic sortant
  (non-stateful) - désactivé définitivement, cf décision d'architecture
  précédente.
- Validé de bout en bout : certificat Let's Encrypt obtenu, HTTP/2 200 sur
  https://mastermanager.jyptech.io via conteneur de test (supprimé après test).
- Statut : **validé**.
- Confirmé également sur dev.mastermanager.jyptech.io : certificat Let's
  Encrypt obtenu automatiquement (mécanisme générique par domaine, pas
  spécifique au premier test). Conteneur de test supprimé.
