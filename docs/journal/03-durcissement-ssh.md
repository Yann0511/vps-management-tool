# Phase 3 — Durcissement SSH

## Objectif
Ne plus accepter que l'authentification par clé, restreindre les
connexions aux groupes créés en Phase 2, réduire la surface d'attaque du
service SSH.

## Prérequis
- Phase 2 validée : `yann` connecté par clé, sudo confirmé fonctionnel.
- Point de sécurité vérifié avant de commencer : l'accès SSH était déjà
  exclusivement par clé pour `yann` et `precieux` (le mot de passe ne sert
  qu'à `sudo`, jamais à la connexion SSH — deux mécanismes indépendants).
  Durcir SSH ne pouvait donc casser l'accès d'aucun des deux comptes déjà
  actifs.

## Chronologie détaillée

### 1. Construction du rôle `ssh_hardening`

Fichier clé : `roles/ssh_hardening/templates/99-hardening.conf.j2`
(le nom `99-` s'est révélé être une erreur — voir plus bas) :
```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowGroups admin dev-restricted
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding yes
LoginGraceTime 30
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```
La tâche Ansible valide systématiquement la config avec `sshd -t` **avant**
tout redémarrage du service (sécurité de base : si la validation échoue,
le playbook s'arrête, sshd continue de tourner avec l'ancienne config).

### 2. Premier déploiement — succès apparent, mais...

```bash
ansible-playbook playbooks/03_ssh_hardening.yml -K
```
```
PLAY RECAP
lnb-vps : ok=5 changed=2
```
Connexion testée depuis un **nouveau** terminal (sans fermer l'ancien —
règle de sécurité systématique pour toute modification SSH) :
```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
```
→ fonctionne normalement. Mais en testant ensuite :
```bash
ssh debian@137.74.160.17
```
→ **toujours** une demande de mot de passe, alors que `PasswordAuthentication
no` aurait dû l'empêcher.

### 3. Diagnostic : la config effective ne correspond pas au fichier

```bash
sudo sshd -T | grep -i passwordauthentication
```
```
passwordauthentication yes
```
Alors que notre fichier dit explicitement `no`. Vérification du fichier
principal :
```bash
sudo cat /etc/ssh/sshd_config | grep -n -i "include\|passwordauth"
```
```
12:Include /etc/ssh/sshd_config.d/*.conf
57:PasswordAuthentication no
```
**Cause réelle** : dans `sshd_config`, **la première valeur rencontrée
pour un réglage gagne**, les suivantes sont ignorées silencieusement.
`Include` charge les fichiers du dossier `sshd_config.d/` **par ordre
alphabétique**. Notre fichier s'appelait `99-hardening.conf` — il se
chargeait donc **en dernier**. Un fichier généré par le cloud-init d'OVH
(nommé avec un préfixe numérique inférieur, type `50-...`) définissait
`PasswordAuthentication yes` et gagnait, puisque rencontré en premier.

### 4. Correction : renommer pour charger en priorité

```bash
mv roles/ssh_hardening/templates/99-hardening.conf.j2 \
   roles/ssh_hardening/templates/00-hardening.conf.j2
```
Et dans les tâches Ansible : destination changée de
`/etc/ssh/sshd_config.d/99-hardening.conf` à `00-hardening.conf`, plus une
tâche explicite de suppression de l'ancien fichier `99-` s'il existe
encore (éviter un résidu inutile).

### 5. Deuxième déploiement — validation complète

```bash
ansible-playbook playbooks/03_ssh_hardening.yml -K
sudo sshd -T | grep -i passwordauthentication
```
```
passwordauthentication no
```
```bash
ssh debian@137.74.160.17
```
→ refus **immédiat**, sans même proposer de mot de passe. Confirmation
que `AllowGroups admin dev-restricted` fonctionne aussi : `debian`
n'appartenant à aucun des deux groupes, il est rejeté catégoriquement.

### 6. Effet de bord découvert immédiatement après : Ansible lui-même bloqué

En relançant un playbook juste après :
```
Failed to connect to the host via ssh: debian@137.74.160.17: Permission denied (publickey,password).
```
**Cause** : `ansible.cfg` et `inventory/hosts.ini` utilisaient encore
`remote_user = debian` depuis la Phase 1 — cohérent, puisque `debian`
vient d'être exactement ce qu'on vient de bloquer.

**Correction** :
```ini
# ansible.cfg
remote_user = yann
```
```ini
# inventory/hosts.ini [vps:vars]
ansible_user=yann
```
Point important noté à ce moment : le sudo de `yann` exige un mot de
passe (règle du groupe `admin`, volontairement sans `NOPASSWD`) — chaque
commande `ansible-playbook` doit désormais inclure `-K`.

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| `PasswordAuthentication no` sans effet réel | Notre fichier de config (`99-`) chargé **après** un drop-in cloud-init contradictoire — première valeur rencontrée qui gagne | Renommer en `00-hardening.conf` pour charger en priorité |
| Ansible ne peut plus se connecter après le durcissement | `remote_user` pointait encore vers `debian`, désormais bloqué par `AllowGroups` | Basculer `ansible.cfg`/`inventory` sur `yann` + ajouter `-K` (sudo avec mot de passe) |

## Fichiers produits
- `roles/ssh_hardening/templates/00-hardening.conf.j2`
- `roles/ssh_hardening/tasks/main.yml`
- `roles/ssh_hardening/handlers/main.yml` (redémarrage conditionné à la validation)
- `playbooks/03_ssh_hardening.yml`
- `ansible.cfg` / `inventory/hosts.ini` mis à jour (`remote_user = yann`)

## Leçon la plus importante de cette phase
**Dans `sshd_config`, la première valeur déclarée gagne, pas la dernière**
— l'inverse de la plupart des systèmes de configuration. Un fichier de
durcissement doit être nommé pour se charger **en premier** (`00-`),
jamais en dernier, sous peine d'être silencieusement ignoré par un
réglage antérieur.
