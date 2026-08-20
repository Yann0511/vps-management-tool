# Phase 2 — Comptes utilisateurs (Yann, Précieux, Jean)

> Note de lecture : comme pour la Phase 1, quelques échanges de vérification
> très rapprochés ont été regroupés pour la lisibilité. Commandes et messages
> d'erreur exacts, sans simplification.

## Objectif

Remplacer la dépendance au compte générique `debian` (utilisé en Phase 1
comme premier point d'entrée) par des comptes **nominatifs**, un par
personne, avec deux niveaux de droits distincts.

## Prérequis

- Phase 1 validée (`ansible all -m ping` → `pong`, connexion via `debian`)

## Modèle de droits retenu

| Groupe | Membres | Droits |
|---|---|---|
| `admin` | Yann | sudo complet, mot de passe requis à chaque usage |
| `dev-restricted` | Précieux, Jean | pas de sudo total ; membres du groupe `docker` (accès conteneurs) + 2 commandes sudo précises (`systemctl restart/status docker`) |

Chaque compte est aussi ajouté au groupe `systemd-journal` (lecture des
logs système sans avoir besoin de sudo — principe de moindre privilège).

## Chronologie détaillée

### 1. Construction du rôle Ansible `users`

Fichiers créés :
- `inventory/group_vars/vps.yml` — liste déclarative des comptes à créer,
  avec un système de **placeholder** pour les clés SSH pas encore reçues :
  ```yaml
  users:
    - username: yann
      group: admin
      ssh_public_key: "PLACEHOLDER_COLLER_LA_CLE_PUBLIQUE_DE_YANN"
    - username: precieux
      group: dev-restricted
      ssh_public_key: "PLACEHOLDER_COLLER_LA_CLE_PUBLIQUE_DE_PRECIEUX"
    - username: jean
      group: dev-restricted
      ssh_public_key: "PLACEHOLDER_COLLER_LA_CLE_PUBLIQUE_DE_JEAN"
  ```
- `roles/users/tasks/main.yml` — la tâche de déploiement de clé est
  **conditionnée** (`when: "'PLACEHOLDER' not in item.ssh_public_key"`),
  pour ne jamais écrire une fausse clé si elle n'a pas encore été reçue —
  et affiche un avertissement explicite dans ce cas plutôt que d'échouer
  silencieusement.
- `roles/users/templates/sudoers-admin.j2` et
  `sudoers-dev-restricted.j2` — règles sudo séparées par groupe, chacune
  avec journalisation (`log_input, log_output`) pour la traçabilité.
- `playbooks/02_users.yml`

### 2. Premier lancement — erreur immédiate

```bash
ansible-playbook playbooks/02_users.yml
```
```
[ERROR]: the role 'users' was not found in /home/yann/vps-management-tool/playbooks/roles:/home/yann/.ansible/roles:/usr/share/ansible/roles:/etc/ansible/roles:/home/yann/vps-management-tool/playbooks
```
**Cause** : par défaut, Ansible cherche les rôles dans `playbooks/roles/`
— alors que notre dossier `roles/` vit à la racine du projet (choix
volontaire pour qu'il soit partagé entre tous les playbooks, pas dupliqué
à chaque fois).

**Correction**, dans `ansible.cfg` :
```ini
[defaults]
roles_path = roles
```
Éditée directement à la main (`nano ansible.cfg`) plutôt que de retélécharger
une archive pour un si petit changement.

### 3. Deuxième lancement — succès

```bash
ansible-playbook playbooks/02_users.yml
```
```
TASK [users : Créer les groupes de droits...] 
changed: [lnb-vps] => (item=admin)
changed: [lnb-vps] => (item=dev-restricted)
changed: [lnb-vps] => (item=docker)
ok: [lnb-vps] => (item=systemd-journal)

TASK [users : Créer les comptes utilisateurs nominatifs]
changed: [lnb-vps] => (item=yann)
changed: [lnb-vps] => (item=precieux)
changed: [lnb-vps] => (item=jean)

TASK [users : Déployer la clé publique de chaque utilisateur (si fournie)]
changed: [lnb-vps] => (item=yann)
skipping: [lnb-vps] => (item=precieux)
skipping: [lnb-vps] => (item=jean)

TASK [users : Avertir si une clé publique est encore un placeholder]
ok: [lnb-vps] => (item=precieux) => msg: 'ATTENTION : aucune clé SSH réelle déployée...'
ok: [lnb-vps] => (item=jean) => msg: 'ATTENTION : aucune clé SSH réelle déployée...'

PLAY RECAP
lnb-vps : ok=8 changed=6 unreachable=0 failed=0 skipped=0
```
Exactement le comportement voulu : la clé de Yann (déjà réelle) déployée,
celles de Précieux/Jean proprement ignorées avec avertissement (pas de
faux `authorized_keys` vide).

### 4. Premier obstacle inattendu : le nouveau compte `yann` n'a pas de mot de passe

Un compte fraîchement créé par Ansible n'a **aucun** mot de passe défini —
`sudo` ne peut donc rien accepter tant que ce n'est pas fait. Il fallait
encore utiliser le compte `debian` (toujours actif à ce stade) pour cette
seule opération :
```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes debian@137.74.160.17
sudo passwd yann
```

### 5. Validation du compte `yann`

```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
id yann
```
```
uid=1001(yann) gid=1004(yann) groups=1004(yann),999(systemd-journal),1001(admin),1003(docker)
```
```bash
sudo -l
```
```
[sudo] password for yann:
User yann may run the following commands on vps-e3e022dc:
    (ALL : ALL) ALL
```
```bash
sudo whoami
```
```
root
```
Groupes corrects, sudo fonctionnel, mot de passe bien exigé (friction de
sécurité volontaire, même pour le compte admin).

### 6. Onboarding de Précieux — un bug de terminal en cours de route

Une fois sa vraie clé publique ajoutée dans `group_vars/vps.yml` et le
playbook relancé (dans un **nouveau** terminal WSL, ouvert entre-temps
pour configurer une clé GitHub) :
```bash
ansible-playbook playbooks/02_users.yml
```
```
[ERROR]: Task failed: Failed to connect to the host via ssh: ssh_askpass: exec(/usr/bin/ssh-askpass): No such file or directory
debian@137.74.160.17: Permission denied (publickey,password).
```
**Cause** : nouvelle fenêtre de terminal = nouvel agent SSH, vide. La clé
n'était plus chargée en mémoire.

**Correction** :
```bash
ssh-add -l
```
(confirmé vide : `The agent has no identities.`)
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_vps
```
Nouveau lancement du playbook → succès.

### 7. Mot de passe temporaire pour Précieux — sans repasser par `debian`

Différence importante avec l'étape 4 : cette fois, le compte `yann` avait
déjà tous les droits nécessaires, plus besoin du compte `debian` :
```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
sudo passwd precieux
sudo chage -d 0 precieux
```
`chage -d 0` force le changement de mot de passe dès la première
connexion — évite de compter sur la bonne volonté de la personne pour le
faire spontanément.

Procédure transmise à Précieux pour sa première connexion :
```
ssh -i ~/.ssh/sa_cle_privee precieux@137.74.160.17
passwd        # change le mot de passe temporaire
id
sudo -l       # doit lister UNIQUEMENT 2 commandes docker, jamais "ALL"
```

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| `the role 'users' was not found` | Ansible cherche les rôles dans `playbooks/roles/` par défaut, notre dossier `roles/` est à la racine | `roles_path = roles` dans `ansible.cfg` |
| `sudo` refuse tout pour un compte tout juste créé | Aucun mot de passe local défini à la création par Ansible | `sudo passwd <user>` (via un compte déjà fonctionnel) |
| `ssh_askpass: exec(/usr/bin/ssh-askpass)` | Nouvelle fenêtre de terminal = nouvel agent SSH vide, clé non rechargée | `eval "$(ssh-agent -s)"` puis `ssh-add ~/.ssh/id_ed25519_vps` |

## Fichiers produits

- `inventory/group_vars/vps.yml` (liste `users`)
- `roles/users/tasks/main.yml`
- `roles/users/templates/sudoers-admin.j2`
- `roles/users/templates/sudoers-dev-restricted.j2`
- `playbooks/02_users.yml`

## Leçon la plus importante de cette phase

**Un compte créé par Ansible n'a pas de mot de passe local par défaut** —
penser à le définir explicitement avant de compter dessus pour `sudo`.
Et : **chaque nouvelle fenêtre de terminal WSL repart avec un agent SSH
vide** — réflexe à avoir : `ssh-add -l` avant de s'inquiéter d'un
`Permission denied` qui n'en est pas vraiment un.
