# Phase 11 — Sauvegardes applicatives (restic + Backblaze B2)

## Objectif
Une sauvegarde chiffrée, automatique, hébergée **en dehors** d'OVH —
un snapshot VPS seul n'est ni applicativement cohérent, ni protégé contre
un incident chez le même hébergeur.

## Prérequis
- Phase 9 validée (prod fonctionnelle, données réelles à protéger)

## Décisions prises avant de coder quoi que ce soit

- **Un bucket par projet** (`jyptech-backups-mastermanager`), pas un
  bucket générique partagé — une clé compromise ne doit compromettre
  qu'un seul projet, même logique que les réseaux Docker isolés par
  projet (Phase 6).
- **Seule la prod est sauvegardée** — dev est traité comme jetable
  (confirmé par l'incident de volume de la Phase 9).

## Chronologie détaillée

### 1. Création du bucket Backblaze B2

```
backblaze.com/cloud-storage → Start Free → compte créé
B2 Cloud Storage → Buckets → Create a Bucket
→ Bucket Unique Name : jyptech-backups-mastermanager
→ Files in Bucket are : Private
→ Default Encryption : Enable (gratuit, couche supplémentaire — restic
  chiffre déjà avant l'envoi, mais autant cumuler les protections)
→ Object Lock : Disable (empêcherait restic de supprimer les anciennes
  sauvegardes lors de la rotation automatique)
→ Create a Bucket
```

### 2. Création de la clé d'application, scopée au bucket

```
Application Keys → Add a New Application Key
→ Name of Key : MasterManager
→ Allow access to Bucket(s) : jyptech-backups-mastermanager
→ Type of Access : Read and Write (restic doit pouvoir supprimer les
  anciennes sauvegardes lors de la rotation, pas seulement écrire)
→ Allow List All Bucket Names : décoché (pas besoin de voir les autres
  buckets, moindre privilège)
→ File name prefix : vide
→ Duration : vide (pas d'expiration — le risque est déjà limité par le
  scope au bucket unique, contrairement au token GitHub qui, lui, avait
  une portée plus large sur le compte)
→ Create New Key
```
`keyID` et `applicationKey` affichés une seule fois — copiés
immédiatement.

### 3. Un troisième secret, distinct des deux précédents : le mot de passe de chiffrement restic

Point de sécurité insisté avant de continuer : ce mot de passe **n'est
récupérable nulle part en cas de perte** — contrairement à un token
GitHub regénérable, le perdre rend **toutes** les sauvegardes existantes
définitivement illisibles, même si elles restent physiquement présentes
chez Backblaze.
```bash
openssl rand -base64 32
```
→ copié immédiatement dans un gestionnaire de mots de passe, avant même
de continuer la configuration.

### 4. Construction du rôle `backup`

Script `backup-mastermanager-prod.sh` : dump `mysqldump`, copie des
fichiers applicatifs via `docker compose cp app:/var/www/html/storage/app/.`
(pas besoin de connaître le nom exact du volume Docker sous-jacent —
copie depuis le conteneur déjà en cours d'exécution), `restic backup`
avec tag `mastermanager-prod`, puis rotation :
```bash
restic forget --tag mastermanager-prod \
  --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```
Auto-initialisation idempotente : `restic snapshots || restic init` en
tête de script — pas besoin d'étape manuelle séparée pour le tout premier
lancement.

### 5. Premier déploiement — erreur immédiate

```bash
ansible-playbook playbooks/14_backup.yml -K
```
```
[ERROR]: Task failed: Failed to find required executable "crontab" in
paths: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```
**Cause** : le paquet `cron` lui-même n'avait jamais été installé sur ce
VPS — rien avant cette phase n'en avait eu besoin.

**Correction**, ajoutée avant la tâche de planification :
```yaml
- ansible.builtin.apt: {name: cron, state: present}
- ansible.builtin.systemd: {name: cron, enabled: true, state: started}
```
Deuxième lancement → succès complet.

### 6. Fichier de secrets — jamais via Ansible, jamais via Git

```bash
sudo nano /etc/restic/mastermanager-prod.env
```
```bash
export B2_ACCOUNT_ID="003e79b76dc46300000000001"
export B2_ACCOUNT_KEY="<application key Backblaze>"
export RESTIC_REPOSITORY="b2:jyptech-backups-mastermanager:"
export RESTIC_PASSWORD="<mot de passe généré à l'étape 3>"
```
```bash
sudo chmod 600 /etc/restic/mastermanager-prod.env
sudo chown root:root /etc/restic/mastermanager-prod.env
```

### 7. Premier test manuel — avant de faire confiance au cron

```bash
sudo /usr/local/sbin/backup-mastermanager-prod.sh
```
→ les 4 étapes (dump, copie, init, sauvegarde) réussies, `Sauvegarde
terminée avec succès.`

```bash
sudo bash -c 'source /etc/restic/mastermanager-prod.env && restic snapshots'
```
→ un snapshot listé, tag `mastermanager-prod` confirmé.

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| `Failed to find required executable "crontab"` | Le paquet `cron` n'était jamais installé sur ce VPS | Ajouter son installation + activation du service dans le rôle |

## Fichiers produits
- `roles/backup/tasks/main.yml`
- `roles/backup/templates/backup-mastermanager-prod.sh.j2`
- `playbooks/14_backup.yml`
- `/etc/restic/mastermanager-prod.env` (créé manuellement sur le VPS, jamais versionné)

## Leçon la plus importante de cette phase
**Un secret de chiffrement n'est pas comme les autres** — contrairement à
un token qu'on peut toujours régénérer, un mot de passe de chiffrement
perdu rend des données par ailleurs intactes définitivement
inaccessibles. Il mérite un traitement encore plus prudent qu'un simple
token d'API : sauvegardé dans un gestionnaire de mots de passe avant même
de terminer la configuration qui l'utilise.
