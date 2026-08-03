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

## Phase 4 — Firewall (ufw) + fail2ban
- Rôle `firewall` créé et exécuté avec succès (`ansible-playbook playbooks/04_firewall.yml -K`).
- ufw actif : politique par défaut deny (entrée) / allow (sortie), ports
  ouverts : 22/tcp (LIMIT, anti brute-force), 80/tcp, 443/tcp (IPv4 + IPv6).
- fail2ban actif sur SSH (bantime 3600s, findtime 600s, maxretry 4) —
  déjà validé en conditions réelles : IP 195.178.110.30 automatiquement
  bannie dès le premier test.
- Firewall réseau OVH (Edge Network Firewall) : à activer manuellement
  côté manager OVH (Bare Metal Cloud > Network > IP > "..." > Activer le
  Firewall), impossible à automatiser via Ansible — hors du VPS lui-même.
  Règles à répliquer : autoriser TCP 22, 80, 443.
- Statut : **validé côté VPS** (ufw + fail2ban). Firewall réseau OVH en cours
  de configuration manuelle par Yann.

## Complément Phase 4 — Edge Network Firewall OVH
- Activé sur l'IP 137.74.160.17 : règles autoriser TCP 22/80/443 (priorités
  0-2) + règle refuser IPv4 en priorité 19 (toutes évaluées dans le bon ordre).
- IPv6 non disponible sur ce produit OVH (limitation documentée officiellement,
  pas une omission) — compensé par les règles ufw déjà actives en IPv6 sur
  le VPS lui-même (défense en profondeur).
- Statut : **Phase 4 entièrement validée** (ufw + fail2ban + Edge Network Firewall).
