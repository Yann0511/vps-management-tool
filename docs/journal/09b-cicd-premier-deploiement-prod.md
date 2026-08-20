# Phase 9b — CI/CD : premier déploiement en production

> Suite directe de `09a-cicd-mise-en-place.md`. Cette phase couvre tout ce
> qui s'est passé entre "le pipeline dev fonctionne" et "la prod tourne
> réellement".

## Objectif
Faire passer le code validé sur `develop` vers `production`, et obtenir
un premier déploiement prod réussi — en gardant un vrai contrôle humain
sur le moment exact du déploiement (pas d'automatisme total sur cet
environnement).

## Prérequis
- Phase 9a validée (dev fonctionnel de bout en bout)

## Chronologie détaillée

### 1. Faire passer le code de `develop` vers `production`

Étapes exactes, via l'interface GitHub :
```
Repo → onglet "Pull requests" → bouton "New pull request"
→ base: production   compare: develop
→ bouton "Create pull request"
→ (relecture du diff)
→ bouton "Merge pull request" → confirmer
```
Ce merge déclenche **automatiquement** le job `build` (le déclencheur
`on: push: branches: [develop, production]` couvre les deux) — build des
images taguées `production-<sha>`, poussées vers GHCR. **Aucun
déploiement ne se lance à ce stade** : `deploy-dev` a une condition
`if: github.ref == 'refs/heads/develop'`, qui exclut naturellement
`production`.

### 2. Pourquoi la prod n'est jamais automatique — deuxième mur payant rencontré

Tentative initiale : créer un **Environment** GitHub nommé `production`
avec "Required reviewers", pour forcer une approbation avant tout
déploiement automatique.
```
Repo → Settings → Environments → New environment → "production"
→ Configure environment
```
Le bouton/case "Required reviewers" n'apparaissait pas.

Recherche effectuée pour confirmer (sujet de tarification, à vérifier
plutôt que deviner) : **"Required reviewers" sur les Environments, pour
un dépôt privé, nécessite GitHub Enterprise** — un palier au-dessus de ce
qu'on avait déjà accepté de ne pas payer en Phase 8 (Team suffisait pour
la protection de branche, mais pas pour ça).

### 3. Solution retenue : déclenchement manuel natif (`workflow_dispatch`)

Fonctionnalité GitHub Actions native, disponible sur **tous les plans**,
gratuite. Un fichier séparé, `.github/workflows/deploy-prod.yml` :
```yaml
on:
  workflow_dispatch:
    inputs:
      image_tag:
        description: "Tag de l'image à déployer"
        required: true
        type: string
```
Par défaut, seules les personnes avec un accès en écriture au repo
peuvent déclencher un workflow manuel — protection native, sans avoir
besoin d'Enterprise.

**Comment le déclencher, précisément** :
```
Repo → onglet "Actions"
→ menu de gauche : "Deploy to Production (manuel)"
→ bouton "Run workflow" (en haut à droite)
→ menu déroulant "Use workflow from" : sélectionner "production"
  (⚠️ piège rencontré : reste sur "develop" par défaut si on ne le
  change pas explicitement)
→ champ "image_tag" : coller le tag exact (voir piège ci-dessous)
→ bouton "Run workflow"
```

### 4. Bug — mauvaise branche sélectionnée

Premier essai : run visible dans Actions avec `develop` affiché à côté du
nom du commit, alors que la prod venait d'être mise à jour. Le menu
déroulant "Use workflow from" garde `develop` sélectionné par défaut tant
qu'on ne le change pas explicitement — la seule ligne à surveiller à
chaque déclenchement manuel.

### 5. Créer le `.env` de production

Même structure que pour dev (voir `09a`), avec des valeurs
**différentes** — jamais les mêmes mots de passe qu'en dev :
```bash
sudo mkdir -p /opt/apps/mastermanager/prod
sudo nano /opt/apps/mastermanager/prod/.env
```
```
ENVIRONMENT=prod
DOMAIN=mastermanager.jyptech.io
APP_ENV=production
APP_DEBUG=false
APP_URL=https://mastermanager.jyptech.io
APP_KEY=
DB_DATABASE=mastermanager
DB_USERNAME=mastermanager
DB_PASSWORD=<mot de passe différent de dev>
DB_ROOT_PASSWORD=<mot de passe différent de dev>
REDIS_HOST=redis
QUEUE_CONNECTION=redis
```
```bash
sudo chown ci-deploy:docker /opt/apps/mastermanager/prod/.env
sudo chmod 640 /opt/apps/mastermanager/prod/.env
```

### 6. Incident de terrain, sans rapport avec le code : perte d'accès SSH

En pleine session de débogage du premier run, plus aucun accès SSH :
```bash
ssh -vvv -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
```
```
debug1: connect to address 137.74.160.17 port 22: Connection refused
```
Cause réelle, découverte après coup : travail effectué depuis un **wifi
public** (portail captif d'un établissement recevant du public), qui
bloquait silencieusement le port 22 (souvent seuls les ports 80/443 sont
laissés ouverts sur ce genre de réseau). Confusion supplémentaire : la
première tentative d'accès à la console KVM OVH a atterri sur le mauvais
outil ("OVHcloud Shell", une CLI API, pas une vraie console série) — le
bon chemin :
```
Bare Metal Cloud → Serveurs Privés Virtuels → cliquer sur le nom du VPS
→ onglet "Console" (pas l'icône ">_" de la barre globale)
```
Résolu simplement en **changeant de réseau wifi** — aucun rapport avec
l'infrastructure elle-même, mais un vrai piège de terrain à connaître :
toujours suspecter le réseau local en cas de perte SSH soudaine et
totale, avant de chercher un bug côté serveur.

### 7. Bug — tag d'image mal copié

Une fois l'accès rétabli, le vrai message d'erreur du run (cliquer sur le
job `deploy-prod`, déplier l'étape en échec — pas juste lire
l'avertissement Node.js, sans rapport) :
```
unable to get image 'ghcr.io/jyptech-solutions/mastermanager-nginx:
image_tag=production-5af91aa066c1cd3969ddbec27bf7bbfe02c40110':
Error response from daemon: invalid reference format
```
Cause : le tag collé dans le champ `image_tag` du déclenchement manuel
contenait littéralement `image_tag=` au début — la ligne brute copiée
depuis les logs du job `build` (`echo "image_tag=..." >> $GITHUB_OUTPUT`),
pas seulement la valeur après le `=`.

**La bonne valeur à copier**, uniquement :
```
production-5af91aa066c1cd3969ddbec27bf7bbfe02c40110
```

### 8. Bug — permissions sur `/opt/backups`

Dans le même run, une seconde erreur :
```
mkdir: cannot create directory '/opt/backups': Permission denied
```
Cause : `/opt` appartient à `root`, et `ci-deploy` (le compte qui exécute
le déploiement) n'a — volontairement — aucun droit `sudo`.

**Correction**, dans `roles/ci_deploy/tasks/main.yml` :
```yaml
- name: Créer les dossiers de déploiement par projet et environnement
  ansible.builtin.file:
    path: "/opt/apps/{{ item.0.name }}/{{ item.1 }}"
    owner: ci-deploy
    group: docker
    mode: "0750"
  loop: "{{ projects | subelements('environments') }}"
```
```bash
ansible-playbook playbooks/09_ci_deploy.yml -K
```

### 9. Premier déploiement prod réussi

Relance avec la bonne branche (`production`) et le bon tag (sans
`image_tag=`) :
```
Repo → Actions → "Deploy to Production (manuel)" → Run workflow
→ branche: production → image_tag: production-5af91aa066c1cd3969ddbec27bf7bbfe02c40110
→ Run workflow
```
→ succès.

### 10. Générer l'`APP_KEY` de prod

Même procédure qu'en dev (`09a`, section 13) :
```bash
cd /opt/apps/mastermanager/prod
docker compose exec app php artisan key:generate --show
sudo nano .env   # coller sur APP_KEY=
docker compose up -d --force-recreate app queue scheduler
```

### 11. Bug — confusion entre deux secrets différents, et token perdu

En exécutant `docker compose up -d --force-recreate` **manuellement**
(pas via la CI) juste après avoir généré l'`APP_KEY` :
```
Error response from daemon: error from registry: unauthorized
```
Cause : cette commande utilise la session Docker **locale de `yann`**,
jamais authentifiée à GHCR (seul `ci-deploy`, via la CI, l'était).

En voulant s'authentifier, découverte que le token GHCR généré
précédemment n'avait pas été noté (perdu — normal, un token ne se
réaffiche jamais). Régénéré (`Regenerate token` sur le token existant,
même scope `read:packages`), puis :
```bash
docker login ghcr.io -u Yann0511
# coller le nouveau token comme mot de passe
```

Point de clarification important retenu à ce moment : **l'`APP_KEY`
Laravel et le token GHCR sont deux secrets totalement différents** — le
premier va dans le `.env` de l'application, le second ne sert **jamais**
à ça, uniquement pour `docker login`. Vérification faite pour s'assurer
qu'aucun des deux n'avait été collé au mauvais endroit :
```bash
grep APP_KEY /opt/apps/mastermanager/prod/.env
```

### 12. Bug latent découvert : `.env` jamais resynchronisé avec le vrai tag déployé

En modifiant `.env` à la main puis en relançant `docker compose up`
manuellement, `IMAGE_TAG` retombait sur une ancienne valeur placeholder
(`production-latest`) — jamais mise à jour par un déploiement CI
précédent, qui exporte cette variable seulement dans **sa propre
session**, sans jamais l'écrire sur le disque.

**Correction**, ajoutée dans `deploy.yml` **et** `deploy-prod.yml`, juste
avant `docker compose pull` :
```bash
sed -i "s|^IMAGE_TAG=.*|IMAGE_TAG=${IMAGE_TAG}|" .env || echo "IMAGE_TAG=${IMAGE_TAG}" >> .env
```
Ce correctif, fait sur `develop`, a nécessité une **nouvelle Pull
Request `develop` → `production`** pour être actif sur les prochains
déploiements prod — l'occasion de confirmer que le processus de
promotion de code était bien assimilé, pas juste suivi une fois par
hasard.

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| Bouton "Required reviewers" absent sur l'Environment | Fonctionnalité réservée à GitHub Enterprise pour un dépôt privé | `workflow_dispatch` natif à la place (gratuit, protection par défaut = accès écriture requis) |
| Run lancé sur `develop` au lieu de `production` | Menu déroulant "Use workflow from" reste sur la branche par défaut si non changé | Toujours vérifier/sélectionner la bonne branche avant "Run workflow" |
| `Connection refused` en pleine session | Wifi public bloquant le port 22 (hors de tout contrôle infra) | Changer de réseau ; suspecter le réseau local avant le serveur en cas de perte SSH totale et soudaine |
| `invalid reference format` sur l'image | Tag collé avec le préfixe `image_tag=` littéral au lieu de la seule valeur | Copier uniquement la valeur après le `=` |
| `mkdir: cannot create directory '/opt/backups'` | `ci-deploy` sans sudo, `/opt` appartenant à `root` | Créer les dossiers de déploiement via Ansible, propriétaire `ci-deploy` |
| `unauthorized` en relançant `docker compose up` à la main | Session Docker locale de `yann` jamais authentifiée à GHCR (seul `ci-deploy` l'était) | `docker login ghcr.io -u Yann0511` avec le token classique |
| `.env` gardait un ancien tag après un déploiement manuel | `IMAGE_TAG` jamais réécrit sur disque par la CI, seulement exporté en session | `sed` de synchronisation ajouté dans les deux workflows |

## Fichiers produits
- `.github/workflows/deploy-prod.yml`
- `roles/ci_deploy/tasks/main.yml` (ajout : dossiers de déploiement avec bon propriétaire)
- `.github/workflows/deploy.yml` et `deploy-prod.yml` (synchronisation `IMAGE_TAG` → `.env`)

## Leçon la plus importante de cette phase
**Un menu déroulant qui garde une valeur par défaut est un piège
classique** — toujours vérifier explicitement la branche avant de
déclencher un déploiement manuel, chaque fois, sans exception. Deuxième
leçon : deux secrets qui "se ressemblent" dans leur usage (ici, deux
tokens/clés à coller quelque part) doivent être nommés et documentés
assez précisément pour ne jamais être confondus sous pression.
