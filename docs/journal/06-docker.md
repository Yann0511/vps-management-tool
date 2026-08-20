# Phase 6 — Docker Engine + réseaux isolés par projet

## Objectif
Installer Docker Engine (version officielle, pas le paquet `docker.io` de
Debian, souvent daté) et préparer les réseaux isolés qui serviront de
fondation à Traefik et aux futurs conteneurs applicatifs.

## Prérequis
- Phase 5 validée.

## Modèle réseau retenu
- `traefik-public` — réseau **unique et partagé**, celui que Traefik
  utilisera pour router vers n'importe quel projet, présent ou futur.
- `<projet>-<environnement>-internal` — un réseau **interne**
  (`--internal`, sans accès Internet direct) par projet et par
  environnement, pour le trafic base de données/cache. Traefik n'y a
  jamais accès.

## Chronologie détaillée

### 1. Installation depuis le dépôt officiel Docker

```bash
sudo apt-get install -y ca-certificates curl gnupg
# clé GPG + dépôt officiel Docker (pas docker.io de Debian)
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin
```
Configuration du daemon (`/etc/docker/daemon.json`) : logs bornés
(`10m` × 3 fichiers, pour éviter qu'un conteneur bavard ne remplisse le
disque) et `live-restore` activé (les conteneurs survivent à un
redémarrage du daemon Docker).

### 2. Réseaux créés de façon déclarative

Déclaration dans `inventory/group_vars/vps.yml` :
```yaml
projects:
  - name: lnb
    environments:
      - dev
      - prod
```
(le nom `lnb` a été renommé en `mastermanager` un peu plus tard, voir
section 4 — le nom du **client** LNB et le nom du **produit**
Mastermanager sont deux choses différentes, la confusion a été clarifiée
au début de la Phase 7)

Création idempotente sans dépendance à une collection Ansible
supplémentaire — simple vérification du code retour :
```yaml
- ansible.builtin.command: docker network create traefik-public
  failed_when: "'already exists' not in stderr and rc != 0"
```

### 3. Déploiement — succès du premier coup

```bash
ansible-playbook playbooks/06_docker.yml -K
ansible all -m command -a "docker --version" -b -K
```
```
Docker version 29.7.1, build e9452d6
```
```bash
ansible all -m command -a "docker network ls" -b -K
```
```
traefik-public      bridge    local
lnb-dev-internal    bridge    local
lnb-prod-internal   bridge    local
```
```bash
ansible all -m command -a "docker run --rm hello-world" -b -K
```
→ image téléchargée et exécutée avec succès, confirmant que le moteur
fonctionne réellement, pas juste "installé".

### 4. Renommage du projet — `lnb` devient `mastermanager`

Clarification survenue en préparant la Phase 7 : le VPS appartient à
l'entreprise **Jyptech**, et héberge potentiellement plusieurs projets —
**Mastermanager** est le nom du produit/logiciel (cohérent avec les
entités "Masters" du modèle métier), **LNB** est le nom du client. Les
deux ne devaient pas être confondus dans les noms techniques.

```bash
sed -i 's/name: lnb/name: mastermanager/' inventory/group_vars/vps.yml
ansible-playbook playbooks/06_docker.yml -K
```
→ crée `mastermanager-dev-internal` et `mastermanager-prod-internal` en
plus de l'existant (rien de destructeur). Nettoyage des anciens réseaux,
devenus inutiles (jamais attachés à un vrai conteneur) :
```bash
ansible all -m command -a "docker network rm lnb-dev-internal lnb-prod-internal" -b -K
```

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| Aucun bug technique à ce stade | — | — |
| Confusion de nommage (`lnb` vs `mastermanager`) | Le nom du client et le nom du produit avaient été mélangés dès la première déclaration du projet | Renommage via `projects[].name`, réseaux recréés, anciens supprimés |

## Fichiers produits
- `roles/docker/tasks/main.yml`
- `roles/docker/templates/daemon.json.j2`
- `roles/docker/handlers/main.yml`
- `playbooks/06_docker.yml`
- `inventory/group_vars/vps.yml` (ajout de la liste `projects`)

## Leçon la plus importante de cette phase
Externaliser la liste des projets dans une variable déclarative
(`projects:`) plutôt que de coder un nom en dur dans les rôles a permis
de renommer tout le modèle réseau en une seule commande `sed` + un
redéploiement — sans toucher à un seul fichier de rôle Ansible. C'est
exactement l'intérêt d'un outil pensé pour être réutilisable dès le
départ.
