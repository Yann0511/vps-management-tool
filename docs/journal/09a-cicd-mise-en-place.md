# Phase 9a — CI/CD : mise en place du pipeline jusqu'au premier déploiement dev

> Cette phase est la plus dense de tout le projet — scindée en deux
> fichiers. Celui-ci couvre la construction du pipeline jusqu'au premier
> déploiement réussi sur l'environnement de test. La suite (premier
> déploiement en production) est dans `09b-cicd-premier-deploiement-prod.md`.

## Objectif
Que chaque push sur `develop` construise et déploie automatiquement
l'application en environnement de test, sans jamais faire transiter un
secret par un compte personnel.

## Prérequis
- Phase 8 validée (organisation, branches `develop`/`production`)
- Phase 7 validée (Traefik + TLS fonctionnels)

## Chronologie détaillée

### 1. Compte de service dédié sur le VPS (`ci-deploy`)

Même principe que partout ailleurs : GitHub Actions n'utilise **jamais**
le compte personnel `yann`. Un compte de service créé (`ci-deploy`),
membre du groupe `docker` uniquement (aucun sudo), avec une clé SSH
dédiée, restreinte (`no-agent-forwarding,no-X11-forwarding,no-port-forwarding,no-pty`).

Point de configuration oublié puis corrigé : `AllowGroups` (Phase 3) ne
listait que `admin dev-restricted` — il fallait y ajouter `ci-deploy`,
sans quoi la clé de déploiement aurait été refusée exactement comme
`debian` l'avait été.

```bash
ssh-keygen -t ed25519 -C "ci-deploy-mastermanager" -f ~/.ssh/ci_deploy_mastermanager -N ""
```
(sans passphrase — cette clé vit uniquement dans un secret GitHub chiffré,
jamais tapée à la main)

### 1bis. Configuration exacte des secrets sur GitHub (clic par clic)

Sur le repo `mastermanager` :
```
Settings (onglet en haut du repo)
→ Secrets and variables (menu de gauche)
→ Actions
→ bouton "New repository secret" (en haut à droite)
```
Trois secrets créés, chacun avec le même cycle (Name → Secret → bouton
"Add secret") :

| Name (exact) | Secret (valeur) |
|---|---|
| `VPS_HOST` | `137.74.160.17` |
| `VPS_SSH_USER` | `ci-deploy` |
| `VPS_SSH_PRIVATE_KEY` | contenu complet de `~/.ssh/ci_deploy_mastermanager` (voir bug ci-dessous — les lignes `BEGIN`/`END` sont obligatoires) |

Pour récupérer la clé privée à coller dans `VPS_SSH_PRIVATE_KEY` :
```bash
cat ~/.ssh/ci_deploy_mastermanager
```
Copier **tout**, du premier tiret de `-----BEGIN OPENSSH PRIVATE KEY-----`
jusqu'au dernier tiret de `-----END OPENSSH PRIVATE KEY-----` inclus.

Vérification après création : la page "Actions secrets" doit lister les
3 noms exacts ci-dessus (les valeurs restent toujours masquées par
GitHub une fois enregistrées — normal, aucun moyen de les relire, y
compris pour l'administrateur).

**Petit bug de manipulation** : premier essai avec la clé privée copiée
**sans** les lignes `-----BEGIN OPENSSH PRIVATE KEY-----` /
`-----END...-----` → `ssh: no key found` côté GitHub Actions. Corrigé en
recopiant le bloc complet.

### 2. Absence de Dockerfile — à construire de zéro

Le projet n'avait pas encore de Dockerfile. Décision prise : **séparer**
les images PHP-FPM et Nginx (pas un conteneur unique) — bonne pratique
Docker standard, pattern immédiatement reconnaissable par un futur
développeur, cohérent avec l'objectif d'outil réutilisable.

`docker/php.Dockerfile` (multi-étapes : Composer, puis PHP 8.1 — voir bug
plus bas) et `docker/nginx.Dockerfile`, communiquant via le réseau Docker
interne (`fastcgi_pass app:9000`), sans volume partagé à synchroniser.

### 3. Workflow GitHub Actions — premier jet

`.github/workflows/deploy.yml` : job `build` (build + push GHCR des deux
images), job `deploy-dev` (copie du `docker-compose.yml` via
`appleboy/scp-action`, puis déploiement via `appleboy/ssh-action`).

**Comment ce fichier a été créé** : directement via l'interface GitHub
(pas de clone local disponible à ce stade) :
```
Repo → bouton "Add file" (au-dessus de la liste de fichiers)
→ "Create new file"
→ nom du fichier : .github/workflows/deploy.yml
  (taper le / crée automatiquement les dossiers .github et workflows)
→ coller le contenu dans l'éditeur
→ en bas de page : "Commit directly to the develop branch"
→ bouton "Commit new file"
```

**Comment ce déploiement se déclenche** : `deploy-dev` n'a besoin
d'**aucune action manuelle**. Le déclencheur `on: push: branches:
[develop]` fait que **n'importe quel commit poussé sur `develop`** lance
automatiquement le workflow. Se rendre dans l'onglet **Actions** du repo
pour suivre l'exécution en direct (liste des runs, statut de chaque job).

### 4. Bug — faute de casse dans un nom de fichier

```
Build & push image PHP-FPM
Error: failed to read dockerfile: open Dockerfile: no such file or
directory
```
Cause : `docker/php.DockerFile` au lieu de `docker/php.Dockerfile`
(casse incorrecte). Corrigé.

### 5. Incident GitHub, indépendant de notre configuration

```
build : The job was not acquired by Runner of type hosted even after
multiple attempts
Internal server error. Correlation ID: ...
```
Vérification sur `githubstatus.com` : un vrai incident GitHub Actions en
cours ce jour-là, touchant des utilisateurs dans le monde entier. Rien à
corriger côté projet. Un détail important retenu : GitHub a limité la
réception de webhooks pendant l'incident — certains événements de push
n'ont jamais déclenché de run et ne se rejouent pas automatiquement
même une fois l'incident résolu. Solution : un commit vide pour forcer un
nouvel événement propre :
```bash
git commit --allow-empty -m "Relance CI après incident GitHub Actions"
git push
```

### 6. Bug — `.dockerignore` trop large

```
failed to compute cache key: ... "/docker/nginx.conf": not found
```
Cause : le `.dockerignore` excluait le dossier `docker/` entier — y
compris de ce que les `Dockerfile` reçoivent comme contexte de
construction, alors que `nginx.Dockerfile` a justement besoin d'y lire
`docker/nginx.conf`. Corrigé en retirant `docker` de `.dockerignore`.

### 7. Bug — limite ufw qui casse le transfert de fichier

```
drone-scp error: dial tcp ***:22: i/o timeout
```
Diagnostic : `fail2ban-client status sshd` montrait des IP bannies au
moment exact du run. Cause réelle, plus précise : `appleboy/scp-action`
ouvre **plusieurs connexions SSH rapprochées** (une pour le transfert, une
pour le déploiement) — suffisant pour déclencher la règle `22/tcp LIMIT`
posée en Phase 4 (~6 tentatives/30s).

**Correction structurelle** : consolider tout en **une seule connexion
SSH** par déploiement — le contenu de `docker-compose.yml` encodé en
base64 et transmis en une seule commande `ssh-action`, plutôt que
`scp-action` + `ssh-action` séparés :
```yaml
- run: echo "content=$(base64 -w0 docker/docker-compose.yml)" >> "$GITHUB_OUTPUT"
- uses: appleboy/ssh-action@v1
  with:
    script: |
      echo '${{ steps.compose.outputs.content }}' | base64 -d > .../docker-compose.yml
      docker compose pull && docker compose up -d
```
(un premier essai avec un `heredoc` shell classique a cassé si le fichier
source n'avait pas de retour à la ligne final — le `base64` élimine
complètement cette classe de problème)

### 8. Bug — authentification GHCR manquante côté VPS

```
Error response from daemon: error from registry: unauthorized
```
Cause : les images poussées par la CI (via `GITHUB_TOKEN`, éphémère) sont
**privées** par défaut. Le VPS, lui, n'a jamais eu d'autorisation pour
les **télécharger**. Solution : un token classique GitHub, scope
`read:packages` **uniquement**, connecté une fois sur le compte
`ci-deploy` (jamais stocké dans un fichier versionné) :
```bash
printf '%s' 'TOKEN' | ssh -i ~/.ssh/ci_deploy_mastermanager ci-deploy@IP \
  "docker login ghcr.io -u Yann0511 --password-stdin"
```
Petit bug de manipulation en cours de route : tentative de connexion
interactive classique (`ssh ci-deploy@IP` puis `docker login` à la main)
→ `PTY allocation request failed` — normal, la clé `ci-deploy` est
volontairement restreinte avec `no-pty`. D'où la commande en une seule
ligne via `stdin`, sans session interactive.

### 9. Bug — version PHP incompatible avec les dépendances

```
Fatal error: Uncaught RuntimeException: Composer detected issues in your
platform: Your Composer dependencies require a PHP version ">= 8.2.0".
You are running 8.1.34.
```
Découverte annexe importante : PHP 8.1 est **en fin de vie depuis
décembre 2025** (vérifié, pas supposé) — pas seulement un problème de
compatibilité technique, un vrai risque de sécurité pour une application
financière. Décision : passer directement à **PHP 8.3** (compatible avec
`"php": "^8.1"` du `composer.json`, support sécurité jusqu'à fin 2027).

### 10. Bug — base de données jamais créée

```
SQLSTATE[HY000] [2002] php_network_getaddresses: getaddrinfo for mysql
failed: Temporary failure in name resolution
```
Cause : le `.env` de dev avait des variables `DB_*` vides — l'image
officielle `mysql:8.0` **refuse de démarrer** sans `MYSQL_ROOT_PASSWORD`
défini. Le conteneur `mysql` n'existant tout simplement pas, son nom
n'était pas résolvable dans le réseau Docker.

**Rappel de la création exacte du `.env`** (à faire une seule fois par
environnement, jamais via Git/Ansible) :
```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
sudo mkdir -p /opt/apps/mastermanager/dev
sudo nano /opt/apps/mastermanager/dev/.env
```
Contenu (adapté du `.env.example` du projet) :
```
ENVIRONMENT=dev
DOMAIN=dev.mastermanager.jyptech.io
IMAGE_TAG=develop-latest

APP_NAME=Mastermanager
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=https://dev.mastermanager.jyptech.io

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=mastermanager
DB_USERNAME=mastermanager
DB_PASSWORD=<mot de passe fort>
DB_ROOT_PASSWORD=<mot de passe fort différent>

REDIS_HOST=redis
QUEUE_CONNECTION=redis
```
```bash
sudo chown ci-deploy:docker /opt/apps/mastermanager/dev/.env
sudo chmod 640 /opt/apps/mastermanager/dev/.env
```
C'est l'absence de vraies valeurs dans ce fichier, lors du tout premier
essai, qui a causé le bug. Corrigé en complétant le `.env`, puis
nettoyage du volume à moitié initialisé :
```bash
docker compose down
docker volume rm dev_mysql_data
```
Amélioration ajoutée en même temps : `healthcheck` sur le service
`mysql` + `depends_on: condition: service_healthy` pour `app`/`queue`/
`scheduler` — évite qu'ils démarrent avant que MySQL soit vraiment prêt.

### 11. Bug — assets front-end jamais compilés

```
Vite manifest not found at: /var/www/html/public/build/manifest.json
```
Cause : le Dockerfile ne s'occupait que de PHP/Composer, jamais de
Node/npm — aucune étape ne compilait `resources/css/app.css` et
`resources/js/app.js`. Ajout d'une étape de build Node (`npm ci`, avec
`--legacy-peer-deps` vu le mélange de dépendances React/Next/Radix
présentes dans `package.json` mais non utilisées par l'app réelle en
Blade + Alpine) dans **les deux** Dockerfiles (PHP a besoin du
`manifest.json`, Nginx a besoin des fichiers compilés eux-mêmes).

### 12. Bug — URLs générées en HTTP au lieu de HTTPS (mixed content)

Après un premier déploiement fonctionnel, le CSS/JS ne s'appliquait pas
malgré des fichiers correctement compilés et identiques entre les deux
images (vérifié via `docker compose exec app cat public/build/manifest.json`).
Onglet réseau du navigateur : erreurs **"Mixed Block"**.

Cause : Traefik termine le HTTPS, mais la connexion interne Traefik→PHP
se fait en HTTP simple (normal) — sans le savoir, Laravel générait ses
URLs d'assets en `http://` puisqu'il croyait toute la requête non
sécurisée, provoquant un blocage navigateur (contenu HTTP chargé depuis
une page HTTPS).

Correction dans `app/Http/Middleware/TrustProxies.php` :
```php
protected $proxies = '*';
protected $headers =
    Request::HEADER_X_FORWARDED_FOR |
    Request::HEADER_X_FORWARDED_HOST |
    Request::HEADER_X_FORWARDED_PORT |
    Request::HEADER_X_FORWARDED_PROTO;
```
(`'*'` est sûr ici car le conteneur PHP n'est jamais accessible
directement depuis l'extérieur — Traefik est le seul "proxy" possible en
pratique)

Erreur de syntaxe rencontrée en cours de route :
`Undefined constant Illuminate\Http\Request::HEADER_X_FORWARDED_ALL` —
cette constante combinée n'existe pas, il faut combiner les 4 constantes
individuelles avec `|`.

### 13. Dernière étape manuelle : générer l'`APP_KEY`

Le `.env` créé à l'étape 10 laisse volontairement `APP_KEY=` vide — cette
clé ne peut être générée qu'une fois l'image applicative construite et
déployée au moins une fois (elle nécessite `artisan`, donc le conteneur).

```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
cd /opt/apps/mastermanager/dev
docker compose exec app php artisan key:generate --show
```
```
base64:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX=
```
Copier cette valeur dans le `.env` :
```bash
sudo nano .env
# APP_KEY=base64:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX=
```
Puis recréer les conteneurs concernés pour qu'ils relisent le `.env` (un
simple `restart` ne suffit pas — les variables d'environnement ne sont
chargées qu'à la création du conteneur) :
```bash
docker compose up -d --force-recreate app queue scheduler
```

### 14. Validation finale de cette première partie

```bash
curl -I https://dev.mastermanager.jyptech.io
```
```
HTTP/2 200
```
CSS/JS chargés correctement (confirmé visuellement dans le navigateur).
**Premier déploiement dev réussi de bout en bout.**

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| `ssh: no key found` | Clé privée collée sans les lignes BEGIN/END | Recopier le bloc complet |
| `open Dockerfile: no such file or directory` | Faute de casse (`DockerFile` au lieu de `Dockerfile`) | Renommer correctement |
| Runner GitHub introuvable / Internal server error | Incident GitHub Actions réel (vérifié sur githubstatus.com) | Attendre résolution + commit vide pour rejouer l'événement perdu |
| `"/docker/nginx.conf": not found` | `.dockerignore` excluait `docker/` du contexte de build | Retirer `docker` du `.dockerignore` |
| `drone-scp error: dial tcp ...: i/o timeout` | Limite ufw (22/tcp LIMIT) déclenchée par 2-3 connexions SSH rapprochées | Consolider en une seule connexion SSH (base64) |
| `unauthorized` au `docker compose pull` | Images privées, VPS jamais authentifié à GHCR | Token classique `read:packages`, `docker login` one-shot |
| `PTY allocation request failed` | Clé `ci-deploy` avec `no-pty`, tentative de session interactive | Commande unique via `stdin`, pas de session |
| `Composer detected issues... PHP >= 8.2.0` | PHP 8.1 EOL, dépendances exigeant 8.2+ | Passer à PHP 8.3 |
| `getaddrinfo for mysql failed` | `.env` avec `DB_*` vides, MySQL refuse de démarrer sans mot de passe root | Compléter le `.env`, nettoyer le volume, ajouter un healthcheck |
| `Vite manifest not found` | Assets front-end jamais compilés dans l'image | Étape `npm ci && npm run build` dans les deux Dockerfiles |
| CSS/JS bloqués (Mixed Content) | Laravel générait des URLs `http://` derrière un Traefik en HTTPS | `TrustProxies` avec `proxies = '*'` |

## Fichiers produits
- `roles/ci_deploy/tasks/main.yml`
- `docker/php.Dockerfile`, `docker/nginx.Dockerfile`, `docker/nginx.conf`
- `docker/docker-compose.yml`
- `.github/workflows/deploy.yml`
- `app/Http/Middleware/TrustProxies.php` (modifié)

## Leçon la plus importante de cette phase
La très grande majorité de ces bugs n'avaient **rien à voir avec Ansible
ou l'infrastructure elle-même** — ils venaient de l'interaction entre des
couches individuellement correctes (ufw + SCP, Traefik + Laravel, Docker
+ Composer). Le bon réflexe à chaque fois a été de lire le message
d'erreur **littéralement** (pas de le survoler) et de vérifier une
hypothèse à la fois, plutôt que de changer plusieurs choses en même
temps en espérant que ça passe.
