# Runbook — Restauration depuis une sauvegarde

> ⚠️ Cette procédure n'a, à ce jour, **jamais été testée en conditions
> réelles** — seule la sauvegarde elle-même a été validée (Phase 11). Il
> est fortement recommandé de suivre ce runbook une première fois "à
> blanc" (étapes 1 à 4, vers un dossier de test) avant d'en avoir besoin
> pour de vrai, plutôt que de découvrir un problème le jour d'un
> incident réel.

## 1. Lister les sauvegardes disponibles

```bash
ssh -i ~/.ssh/id_ed25519_vps yann@<IP_VPS>
sudo bash -c 'source /etc/restic/mastermanager-prod.env && restic snapshots'
```
Repérer l'identifiant du snapshot voulu (colonne `ID`, ou une date).

## 2. Avant toute restauration réelle : sauvegarder l'état actuel

Même si l'état actuel semble cassé, il peut contenir des données plus
récentes que la sauvegarde qu'on s'apprête à restaurer :
```bash
sudo /usr/local/sbin/backup-mastermanager-prod.sh
```

## 3. Restaurer vers un dossier temporaire — jamais directement sur la prod

```bash
sudo mkdir -p /opt/restore-test
sudo bash -c 'source /etc/restic/mastermanager-prod.env && \
  restic restore <snapshot-id> --target /opt/restore-test'
```

## 4. Vérifier le contenu restauré

```bash
ls -la /opt/restore-test/opt/backups/restic-staging/mastermanager-prod/
```
Doit contenir `mastermanager-prod.sql` et le dossier `storage_data/`.

**Si ce n'est qu'un test** (pas un vrai incident) : s'arrêter ici. La
procédure fonctionne si ces fichiers sont présents et lisibles.

## 5. Restauration réelle — base de données

```bash
cd /opt/apps/mastermanager/prod
set -a; source .env; set +a
docker compose exec -T mysql mysql -u root -p"$DB_ROOT_PASSWORD" "$DB_DATABASE" \
  < /opt/restore-test/opt/backups/restic-staging/mastermanager-prod/mastermanager-prod.sql
```

## 6. Restauration réelle — fichiers applicatifs

```bash
docker compose cp \
  /opt/restore-test/opt/backups/restic-staging/mastermanager-prod/storage_data/. \
  app:/var/www/html/storage/app/
```

## 7. Vérification finale

```bash
curl -I https://mastermanager.jyptech.io
```
Se connecter à l'application et vérifier qu'une donnée connue (avant
l'incident) est bien de retour.

## 8. Nettoyage

```bash
sudo rm -rf /opt/restore-test
```

## Pour aller plus loin

Voir `docs/journal/11-sauvegardes.md` pour le détail de la stratégie de
rotation (7 quotidiennes / 4 hebdomadaires / 6 mensuelles) et pourquoi le
mot de passe de chiffrement restic ne peut être remplacé en cas de perte.