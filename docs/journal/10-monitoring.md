# Phase 10 — Monitoring (Netdata + Uptime Kuma)

> Note de numérotation : les fichiers Ansible réels s'appellent
> `playbooks/13_monitoring.yml`, `14_backup.yml`, `15_security_audit.yml`
> — ils reprennent la numérotation du plan initial en 16 phases (Phase 0).
> Ce journal, lui, numérote les fichiers dans l'ordre chronologique réel
> où les choses ont été faites (les phases 10, 11, 12 du plan initial —
> déploiement dev/CI prod/déploiement prod — ont en réalité été fusionnées
> dans les Phases 9a/9b). Les deux numérotations coexistent volontairement,
> chacune ayant son utilité propre.

## Objectif
Savoir immédiatement si le serveur ou l'application a un problème, sans
attendre qu'un client s'en aperçoive.

## Prérequis
- Phase 9 validée (dev + prod fonctionnels)

## Principe retenu
- **Netdata** : supervision interne temps réel (CPU, RAM, disque,
  conteneurs) — jamais exposée publiquement.
- **Uptime Kuma** : supervision externe + alertes — a sa propre
  authentification, exposée via Traefik comme n'importe quelle autre
  application.

## Chronologie détaillée

### 1. DNS pour Uptime Kuma

Même procédure désormais bien maîtrisée qu'aux Phases 6-7 (PlanetHoster →
Domaines → Gestions de domaines → cliquer sur `jyptech.io`) :

| Type | Nom | Valeur |
|---|---|---|
| A | `status` | `137.74.160.17` |

### 2. Construction du rôle `monitoring`

`netdata-docker-compose.yml.j2` — accès système large nécessaire pour
tout mesurer, d'où `network_mode: host`, `pid: host`,
`cap_add: [SYS_PTRACE, SYS_ADMIN]`, montages `/proc`, `/sys`,
`docker.sock` en lecture seule. **Décision de sécurité explicite** :
puisque `network_mode: host` fait écouter Netdata directement sur le
port 19999 du serveur, ce port n'est **jamais** ajouté aux règles ufw —
accès exclusivement via tunnel SSH.

`uptime-kuma-docker-compose.yml.j2` — conteneur classique sur le réseau
`traefik-public`, avec les labels Traefik habituels pointant vers
`status.jyptech.io`.

Variable ajoutée (à la main, jamais via un zip, sur le fichier de
secrets) :
```bash
cat >> inventory/group_vars/vps.yml << 'EOF'
uptime_kuma_domain: "status.jyptech.io"
EOF
```

### 3. Déploiement — succès du premier coup

```bash
ansible-playbook playbooks/13_monitoring.yml -K
ansible all -m command -a "docker ps --filter name=netdata --filter name=uptime-kuma" -b -K
```
→ les deux conteneurs `Up`.

### 4. Accéder à Netdata — via tunnel SSH uniquement

```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes -L 19999:localhost:19999 yann@137.74.160.17
```
Puis, dans un navigateur, `http://localhost:19999` (tant que le tunnel
reste ouvert).

### 5. Petite confusion : "Please sign-in to continue"

Premier chargement de la page : écran "Welcome to Netdata / Please
sign-in to continue". Question posée : fallait-il créer un compte ?

**Clarification** : cet écran concerne uniquement **Netdata Cloud**, un
service en ligne optionnel (jamais activé ici). L'agent local, lui,
fonctionne déjà et collecte les métriques sans aucun compte — le lien
**"Skip and use the dashboard anonymously"**, en bas à droite de l'écran,
donne un accès complet et immédiat.

Confirmé une fois "Skip" cliqué : tableau de bord complet, ~5100
métriques collectées, jauges CPU/RAM/réseau, drill-down possible jusqu'au
détail par cœur CPU, y compris des métriques avancées (Pressure Stall
Information).

### 6. Configurer Uptime Kuma

```
https://status.jyptech.io
```
Premier écran : création du compte admin (email + mot de passe) — géré
entièrement par l'application elle-même, aucune configuration Ansible
nécessaire pour ça. Moniteurs ajoutés ensuite via l'interface (`Add New
Monitor`, type HTTP(s)) pour `mastermanager.jyptech.io` et
`dev.mastermanager.jyptech.io`.

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| Aucun bug technique | — | — |
| Confusion "Please sign-in to continue" | Écran de Netdata Cloud (optionnel), pas l'agent local lui-même | Cliquer "Skip and use the dashboard anonymously" |

## Fichiers produits
- `roles/monitoring/tasks/main.yml`
- `roles/monitoring/templates/netdata-docker-compose.yml.j2`
- `roles/monitoring/templates/uptime-kuma-docker-compose.yml.j2`
- `playbooks/13_monitoring.yml`
- `inventory/group_vars/vps.yml` (`uptime_kuma_domain`)

## Leçon la plus importante de cette phase
Un outil de supervision qui a besoin d'un accès système large (Netdata)
n'a pas forcément besoin d'être exposé publiquement pour être utile — un
tunnel SSH suffit largement pour un usage d'équipe restreinte, et évite
d'ajouter une surface d'attaque supplémentaire pour un outil qui, par
nature, en sait déjà énormément sur le serveur.
