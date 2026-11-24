# Runbook — Restauration depuis une sauvegarde

> Mastermanager v2 (PostgreSQL), environnements `dev` puis `prod`.
> Remplace la procédure de la v1 (mysqldump) le 14/11/2026.
> Dans les commandes, `<env>` vaut `dev` ou `prod`.
>
> ⚠️ Faire une restauration **à blanc sur dev** (étapes 1 à 4 puis 5 à 7
> sur dev) avant d'en avoir besoin pour de vrai en production.

## 1. Lister les sauvegardes disponibles

```bash
ssh -i ~/.ssh/id_ed25519_vps yann@<IP_VPS>
sudo bash -c 'source /etc/restic/mastermanager-<env>.env && restic snapshots --tag mastermanager-<env>'
```
Repérer l'identifiant du snapshot voulu (colonne `ID`, ou une date).

## 2. Avant toute restauration réelle : sauvegarder l'état actuel

Même si l'état actuel semble cassé, il peut contenir des données plus
récentes que la sauvegarde qu'on s'apprête à restaurer :
```bash
sudo /usr/local/sbin/backup-mastermanager.sh <env> --keep-daily 7
```

## 3. Restaurer vers un dossier temporaire — jamais directement sur l'application

```bash
sudo mkdir -p /opt/restore-test
sudo bash -c 'source /etc/restic/mastermanager-<env>.env && \
  restic restore <snapshot-id> --target /opt/restore-test'
```

## 4. Vérifier le contenu restauré

```bash
sudo ls -la /opt/restore-test/opt/backups/restic-staging/mastermanager-<env>/
```
Doit contenir `base.dump`, le dossier `storage_data/` et `env` (copie du
`.env`, avec `APP_KEY` et `IDENTIFIANTS_CLE`).

**Si ce n'est qu'un test** du contenu : s'arrêter ici.

## 5. Restauration réelle — base de données

```bash
R=/opt/restore-test/opt/backups/restic-staging/mastermanager-<env>
cd /opt/apps/mastermanager/<env>
DB_DATABASE=$(grep '^DB_DATABASE=' .env | cut -d= -f2-)
DB_USERNAME=$(grep '^DB_USERNAME=' .env | cut -d= -f2-)
docker compose stop app queue scheduler
sudo cat "$R/base.dump" | docker compose exec -T postgres \
  pg_restore -U "$DB_USERNAME" -d "$DB_DATABASE" --clean --if-exists --no-owner
```

## 6. Restauration réelle — fichiers applicatifs et clés

```bash
docker compose start app
sudo docker compose cp "$R/storage_data/." app:/var/www/html/storage/app/
docker compose exec app chown -R www-data:www-data /var/www/html/storage/app
```
Comparer `APP_KEY` et `IDENTIFIANTS_CLE` du `.env` actuel à ceux de
`$R/env` : s'ils diffèrent (serveur reconstruit), reprendre ceux de la
sauvegarde, sinon les sessions, la double authentification et tous les
liens envoyés deviennent invalides.

## 7. Vérification finale

```bash
docker compose up -d
docker compose exec -u www-data app php artisan optimize
curl -I https://<domaine de l'environnement>/login
```
Se connecter à l'application et vérifier qu'une donnée connue (avant
l'incident) est bien de retour, et qu'une fiche archivée s'ouvre.

Un **502** dans les 10 secondes qui suivent est normal : le conteneur `app`
a pu changer d'adresse, et Nginx la relit au plus toutes les 10 s (ADR 0113
du dépôt mastermanager). Au-delà, regarder `docker compose logs --tail 20
nginx app`. Avant cette correction (24/11/2026), il fallait
`docker compose restart nginx`.

Restauration à blanc de dev faite le 24/11/2026 (snapshot du 23/11 à 03:15,
étapes 1 à 8) : base, fichiers et clés revenus, application de nouveau en
service après le redémarrage de Nginx.

## 8. Nettoyage

```bash
sudo rm -rf /opt/restore-test
```

## Pour aller plus loin

Voir `docs/journal/11-sauvegardes.md` pour le détail de la stratégie de
rotation et pourquoi le mot de passe de chiffrement restic ne peut être
remplacé en cas de perte. Le dépôt mastermanager décrit la pile et le
`.env` dans `docs/exploitation.md`.
