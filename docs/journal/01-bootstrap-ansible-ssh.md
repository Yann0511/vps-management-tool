# Phase 1 — Bootstrap Ansible + première connexion SSH

> Note de lecture : les échanges de dépannage très rapprochés (plusieurs
> tentatives de connexion en quelques minutes) ont été regroupés pour la
> lisibilité. Toutes les commandes et tous les messages d'erreur ci-dessous
> sont exacts, tels que réellement rencontrés — rien n'est simplifié ou
> inventé.

## Objectif

Mettre en place le poste de contrôle Ansible sur la machine de Yann
(Surface Pro, Windows), initialiser le dépôt `vps-management-tool`, et
obtenir une première connexion SSH fiable au VPS — avant de commencer à le
sécuriser.

## Prérequis

- Un VPS OVH tout juste commandé (Debian 13), IP `137.74.160.17`
- Aucun accès configuré dessus (état vierge)

## Pourquoi WSL était nécessaire

Ansible ne fonctionne pas nativement sur Windows — il lui faut un
environnement Linux. Comme le poste de travail est une Surface Pro sous
Windows, WSL (Windows Subsystem for Linux) est devenu une nécessité, pas
une option.

## Chronologie détaillée

### 1. Installer WSL et Ansible

Dans PowerShell, en administrateur :
```powershell
wsl --install -d Debian
```
Redémarrage, puis création d'un utilisateur/mot de passe local à WSL
(sans rapport avec le VPS).

Dans le terminal Debian (WSL) :
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ansible openssh-client git
ansible --version
```

### 2. Générer la clé SSH personnelle

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "yann-vps-admin" -f ~/.ssh/id_ed25519_vps
```
Passphrase définie (obligatoire — une clé privée sans passphrase équivaut
à un mot de passe stocké en clair).

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_vps
```

### 3. Initialiser le dépôt `vps-management-tool`

Structure créée : `ansible.cfg`, `inventory/hosts.ini`, `.gitignore`,
`README.md`, `docs/CHANGELOG.md` — livrés sous forme d'archive à
décompresser dans WSL.

### 4. Première tentative — injection de la clé au moment de la réinstallation OVH

Méthode recommandée par la documentation OVH : coller la clé publique
directement dans le formulaire de réinstallation du VPS, plutôt que de
compter sur une injection après coup (qui ne fonctionne pas sur un VPS
déjà installé).

```bash
cat ~/.ssh/id_ed25519_vps.pub
```
→ collé dans le champ "Votre clé SSH Publique" du manager OVH, avec
`Debian 13` sélectionné comme OS, et la case *"Je ne souhaite pas recevoir
par e-mail les codes d'authentification"* cochée (bon réflexe en théorie —
voir plus bas pourquoi ça a compliqué le dépannage).

### 5. Premier échec : `Connection refused`

```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
```
```
ssh: connect to host 137.74.160.17 port 22: Connection refused
```
**Cause** : le VPS n'avait pas fini de redémarrer après la réinstallation.
Un `ping` a confirmé que l'hôte répondait déjà, mais que SSH n'était pas
encore levé — quelques minutes d'attente suffisaient.

### 6. Deuxième échec : `Permission denied (publickey)`

Une fois le VPS bien actif :
```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes root@137.74.160.17
```
D'abord un avertissement de sécurité (normal après une réinstallation, la
clé d'hôte du serveur a changé) :
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
...
Host key verification failed.
```
Corrigé avec la commande suggérée par SSH lui-même :
```bash
ssh-keygen -f ~/.ssh/known_hosts -R 137.74.160.17
```
Puis, en retentant :
```
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '137.74.160.17' (ED25519) to the list of known hosts.
root@137.74.160.17: Permission denied (publickey).
```
Cette fois, le vrai problème : la clé publique, pourtant bien collée au
bon endroit lors de la réinstallation, était **refusée** par le serveur.

### 7. Tentative de repli par mot de passe — également en échec

```bash
ssh root@137.74.160.17
```
```
root@137.74.160.17's password:
Permission denied, please try again.
```
Mot de passe refusé aussi, malgré une saisie soigneusement vérifiée
(recopié depuis l'email, testé sans espace parasite).

### 8. Diagnostic approfondi avec `ssh -vvv`

```bash
ssh -vvv -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes root@137.74.160.17
```
Extrait clé du résultat :
```
debug1: Offering public key: yann-vps-admin ED25519 SHA256:jEXGFvNDFRuDpiBd5FzbN97ImKtu98xTEghB8bB2Nkw agent
debug1: Authentications that can continue: publickey,password
...
debug1: Next authentication method: password
root@137.74.160.17's password:
debug1: Authentications that can continue: publickey,password
Permission denied, please try again.
```
Ça confirme deux choses en même temps : la clé est bien **envoyée** par le
client (donc pas un problème côté WSL), mais **rejetée** par le serveur —
et le mot de passe testé est réellement incorrect, pas juste mal transmis.
Deux échecs indépendants, pas un seul problème à deux symptômes.

### 9. Bascule vers le mode Rescue OVH

Après plusieurs tentatives infructueuses en `root@`, plutôt que de
continuer à deviner, passage par le mode Rescue — un environnement
totalement indépendant de tout ce qui avait été tenté jusque-là :

1. Manager OVH → VPS → **Rescue** / **Redémarrer en mode secours**
2. Email reçu avec des identifiants **temporaires**, propres à cette
   session rescue (indépendants de la case "pas d'email" cochée plus tôt —
   celle-ci ne concernait que le mot de passe root de l'OS final)
3. Connexion à l'environnement rescue :
   ```bash
   ssh root@137.74.160.17
   ```
   (mot de passe = celui de l'email rescue)
4. Identification du disque réel :
   ```bash
   fdisk -l
   ```
5. Montage :
   ```bash
   mount /dev/vda1 /mnt
   ```
6. Dépôt manuel de la clé, directement sur le disque réel (pas dans
   l'environnement rescue lui-même) :
   ```bash
   mkdir -p /mnt/root/.ssh
   chmod 700 /mnt/root/.ssh
   cat > /mnt/root/.ssh/authorized_keys << 'EOF'
   ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... yann-vps-admin
   EOF
   chmod 600 /mnt/root/.ssh/authorized_keys
   chown -R 0:0 /mnt/root/.ssh
   ```
7. Redémarrage en mode normal depuis le manager OVH.

### 10. La vraie découverte : ce n'était pas un problème de clé du tout

En retestant après le mode Rescue, la connexion a fonctionné — mais avec
un détail resté invisible durant tout le dépannage précédent :

```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
```
a réussi, alors que **`debian@`** était le compte utilisé pour se
connecter, pas `root@`.

**Cause racine de tous les échecs précédents** : sur cette génération de
VPS OVH (`vps-XXXXXXX.vps.ovh.net`), **la connexion SSH root est désactivée
par défaut**. Le compte de connexion réel, créé automatiquement à
l'installation, s'appelle `debian` (avec droits sudo) — pas `root`. Toutes
les tentatives précédentes en `root@...` étaient donc vouées à l'échec
**quelle que soit la qualité de la clé ou du mot de passe** : le mode
Rescue n'a pas "réparé" la clé, il a juste permis de continuer à chercher
jusqu'à tomber sur le bon nom de compte.

### 11. Adapter la configuration Ansible en conséquence

`ansible.cfg` :
```ini
remote_user = debian
```
`inventory/hosts.ini` :
```ini
[vps:vars]
ansible_user=debian
ansible_ssh_private_key_file=~/.ssh/id_ed25519_vps
ansible_become=true
```

### 12. Récupérer l'archive dans le bon système de fichiers

Le zip téléchargé atterrit dans `/mnt/c/Users/.../Downloads/` (le disque
Windows), pas dans WSL :
```bash
sudo apt install -y unzip
unzip /mnt/c/Users/yannk/Downloads/vps-management-tool.zip -d ~/
cd ~/vps-management-tool
```

### 13. Validation finale

```bash
ansible all -m ping
```
```
lnb-vps | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.13"
    },
    "changed": false,
    "ping": "pong"
}
```
```bash
ansible all -m command -a "whoami" -b
```
```
lnb-vps | CHANGED | rc=0 >>
root
```
`pong` confirme la connectivité SSH, `root` (obtenu via `sudo`/`become`)
confirme que l'élévation de privilèges fonctionne. **Phase 1 validée.**

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| `Connection refused` | VPS pas encore complètement démarré après réinstallation | Attendre, vérifier le statut "Actif" avant de tester |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` | Nouvelle clé d'hôte générée par la réinstallation (normal) | `ssh-keygen -f ~/.ssh/known_hosts -R <IP>` |
| `Permission denied (publickey)` en boucle, y compris après réinstallation propre | **Le vrai problème n'était pas la clé** : tentatives faites en `root@`, alors que la connexion root est désactivée par défaut sur cette gamme de VPS OVH | Se connecter en `debian@` (compte réel, avec sudo) |
| Mot de passe root également refusé | Le compte `debian` a un mot de passe différent (envoyé séparément), et root n'accepte de toute façon aucune authentification | Ne jamais chercher à s'authentifier en root sur ce type de VPS |
| `unzip` introuvable / fichiers "invisibles" | L'archive téléchargée reste sur le disque Windows monté (`/mnt/c/...`), pas dans WSL | `unzip /mnt/c/.../fichier.zip -d ~/` puis travailler depuis `~/` |

## Fichiers produits

- `ansible.cfg`
- `inventory/hosts.ini`
- `.gitignore`
- `README.md`
- `docs/CHANGELOG.md` (entrée Phase 1)

## Leçon la plus importante de cette phase

**Sur les VPS OVH récents, ne jamais partir du principe que le compte de
connexion est `root`.** Vérifier d'abord si un compte `debian` (ou
équivalent) existe et si la connexion root est explicitement désactivée —
ça évite exactement la série de fausses pistes vécue ici (clé, mot de
passe, mode Rescue) alors que la cause tenait en une seule ligne.
