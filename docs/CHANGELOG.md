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
- Rôle Ansible `users` créé et exécuté avec succès (failed=0).
- Groupes créés : admin, dev-restricted, docker, systemd-journal.
- Comptes créés : yann (admin), precieux (dev-restricted), jean (dev-restricted).
- Clé SSH déployée pour yann uniquement — connexion par clé confirmée.
- precieux et jean : comptes créés mais sans clé (placeholders en attente de
  leurs fichiers .pub). Ne pas verrouiller debian tant que ces deux comptes
  ne sont pas confirmés fonctionnels.
- Mot de passe sudo local à définir manuellement pour chaque nouveau compte
  (sudo passwd <user>, via le compte debian encore actif).
- Statut : partiellement validé — yann opérationnel, precieux/jean en attente
  de clés publiques.
- Clé SSH réelle de `precieux` déployée (playbook rejoué avec succès).
- Mot de passe temporaire défini via `sudo passwd precieux` (compte yann,
  plus besoin de repasser par debian pour cette opération) + expiration
  immédiate forcée (`sudo chage -d 0 precieux`) pour l'obliger à le changer
  à sa première connexion.
- Statut : `yann` + `precieux` opérationnels. `jean` toujours en attente de clé.
