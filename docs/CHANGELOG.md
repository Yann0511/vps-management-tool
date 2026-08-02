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

## Phase 3 — Durcissement SSH
- Rôle `ssh_hardening` créé : PasswordAuthentication no, PermitRootLogin no,
  AllowGroups admin dev-restricted, X11Forwarding no, AllowAgentForwarding no,
  LoginGraceTime/MaxAuthTries/ClientAlive resserrés.
- Bug découvert et corrigé : premier nommage "99-hardening.conf" se chargeait
  APRÈS un drop-in cloud-init OVH définissant PasswordAuthentication yes —
  dans sshd_config, la première valeur rencontrée gagne. Renommé en
  "00-hardening.conf" pour se charger en priorité.
- Ansible basculé du compte "debian" vers le compte nominatif "yann"
  (remote_user, ansible_user) — debian n'étant plus autorisé en SSH.
- Sudo de yann nécessitant un mot de passe, ansible-playbook doit désormais
  être lancé avec `-K` tant qu'aucun compte de service CI dédié n'existe
  (prévu en Phase 9).
- Statut : **validé** — connexion yann par clé confirmée, debian refusé
  en SSH (clé et mot de passe), sudo -T confirme passwordauthentication no.
- Reste en suspens (non bloquant) : verrouillage local définitif du compte
  debian (`usermod -L debian`), différé jusqu'à confirmation des accès de
  Précieux et Jean, par prudence.
