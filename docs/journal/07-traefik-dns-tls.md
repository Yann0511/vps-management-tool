# Phase 7 — Traefik + DNS + TLS (Let's Encrypt)

> C'est la phase la plus longue et la plus riche en diagnostics de tout le
> projet. Elle mérite d'être lue en entier une fois par quiconque
> administrera ce VPS — les deux bugs rencontrés ici (incompatibilité
> Traefik/Docker, puis le firewall OVH non-stateful) sont subtils et
> pourraient facilement réapparaître sur un futur serveur si on ne sait
> pas déjà où regarder.

## Objectif
Mettre en place Traefik comme unique point d'entrée HTTP/HTTPS, avec
certificats Let's Encrypt générés et renouvelés automatiquement, et
configurer le DNS chez PlanetHoster pour `jyptech.io`.

## Prérequis
- Phase 6 validée (Docker + réseau `traefik-public` créés)

## Partie 1 — Configuration DNS chez PlanetHoster (plus compliqué que prévu)

### 1. Premier obstacle : accès à la zone DNS introuvable

Le bouton "Gérer DNS" du panel PlanetHoster (my.planethoster.com)
redirigeait vers une interface NOC (mg.n0c.com) demandant des identifiants
jamais reçus par email.

Recherche effectuée : les identifiants N0C ne sont pas envoyés par email —
ils sont affichés dans la section **"Informations de Connexion"** de la
page d'aperçu du service, sur `my.planethoster.com`. Cette piste n'a
cependant pas suffi à débloquer la situation.

### 2. Solution de repli envisagée, puis abandonnée : Cloudflare

Procédure complète préparée (créer un compte Cloudflare gratuit, ajouter
le domaine, configurer les enregistrements A en mode "DNS only" — jamais
proxifié, pour ne pas casser le challenge HTTP de Let's Encrypt — puis
changer les serveurs de noms chez PlanetHoster). Cette solution n'a
finalement pas été nécessaire.

### 3. Résolution réelle : contacter le support, et changer de navigateur

Le support PlanetHoster a donné le chemin exact, différent de ce qui avait
été essayé : **Domaines → Gestions de domaines → cliquer directement sur
le nom de domaine `jyptech.io`** (pas sur un bouton "Gérer DNS" à côté).

Le blocage final s'est résolu en changeant simplement de navigateur —
probablement un souci de cache ou d'extension sur le premier.

### 4. Enregistrements créés

| Type | Nom | Valeur |
|---|---|---|
| A | `mastermanager` | `137.74.160.17` |
| A | `dev.mastermanager` | `137.74.160.17` |

(Le nom de projet `mastermanager` — voir journal Phase 6 pour le
renommage depuis `lnb` — a été décidé précisément à ce moment, en
préparant ces enregistrements.)

## Partie 2 — Construction et premier déploiement de Traefik

### 1. Rôle Ansible `traefik`

Fichiers clés :
- `acme.json` créé à l'avance avec permissions strictes (`600`) et
  **jamais écrasé** s'il existe déjà (`force: false`) — Traefik a besoin
  que ce fichier existe *avant* le premier démarrage, sinon Docker le
  monte comme un dossier au lieu d'un fichier.
- `traefik.yml` (config statique) : entrypoints `web`/`websecure` avec
  redirection HTTP→HTTPS automatique, provider Docker avec
  `exposedByDefault: false` (aucun conteneur n'est routé sans le label
  explicite `traefik.enable=true`), résolveur ACME avec challenge HTTP.
- `docker-compose.yml` pour Traefik lui-même, réseau `traefik-public`.

### 2. Email ACME

Demandé explicitement avant de continuer (obligatoire pour les alertes de
renouvellement de certificat) : `admin@jyptech.io` retenu.

### 3. Premier déploiement et premier test

```bash
ansible-playbook playbooks/07_traefik.yml -K
docker ps
```
→ conteneur `traefik` bien démarré. Test de bout en bout avec un
conteneur jetable :
```bash
docker run -d --name test-whoami --network traefik-public \
  --label "traefik.enable=true" \
  --label "traefik.http.routers.whoami.rule=Host(\`mastermanager.jyptech.io\`)" \
  --label "traefik.http.routers.whoami.entrypoints=websecure" \
  --label "traefik.http.routers.whoami.tls.certresolver=letsencrypt" \
  traefik/whoami
curl -I https://mastermanager.jyptech.io
```
```
curl: (60) SSL certificate problem: self-signed certificate
```
Traefik répondait, mais avec son certificat interne par défaut — le vrai
certificat Let's Encrypt n'avait pas pu être obtenu.

## Partie 3 — Bug n°1 : Traefik incompatible avec Docker Engine 29

```bash
docker logs traefik --tail 100
```
```
ERR Failed to retrieve information of the docker client and server host
error="Error response from daemon: client version 1.24 is too old.
Minimum supported API version is 1.40, please upgrade your client to a
newer version" providerName=docker
```
(cette erreur se répétait en boucle, Traefik retentant indéfiniment)

**Cause** : Docker Engine 29 a relevé sa version d'API minimale à 1.40 ;
le client Docker interne de Traefik `v3.3` était codé en dur sur l'API
1.24 — bug connu, corrigé officiellement en Traefik `v3.6.1` (négociation
automatique de version).

**Correction** :
```bash
sed -i 's/traefik:v3.3/traefik:v3.6/' roles/traefik/templates/docker-compose.yml.j2
docker rm -f test-whoami
ansible-playbook playbooks/07_traefik.yml -K
docker logs traefik --tail 20
```
→ plus d'erreur d'API. Nouveau test avec un conteneur `whoami` frais :
```
curl -I https://mastermanager.jyptech.io
```
```
curl: (60) SSL certificate problem: self-signed certificate
```
**Toujours le même symptôme** — ce premier bug résolu en cachait un
second, plus profond.

## Partie 4 — Bug n°2 : le firewall OVH casse tout le trafic sortant

### 1. Premier vrai indice

```bash
docker logs traefik 2>&1 | grep -iE "docker|router|whoami|acme|certificate"
```
```
INF Starting provider *docker.Provider
ERR Unable to obtain ACME certificate for domains
error="cannot get ACME client get directory at
'https://acme-v02.api.letsencrypt.org/directory': unable to communicate
with the API server: error: Get [...]: dial tcp 172.65.32.248:443: i/o
timeout" routerName=whoami@docker rule=Host(`mastermanager.jyptech.io`)
```
Traefik voyait bien le conteneur et son routeur — la détection Docker
fonctionnait. Le vrai problème : impossible de **joindre** Let's Encrypt
depuis l'intérieur d'un conteneur.

### 2. Élimination méthodique des causes possibles

**Hypothèse MTU (fréquente sur OVH/OpenStack)** — écartée :
```bash
ip link show ens3 | grep mtu
```
```
mtu 1500
```

**Le VPS lui-même a bien accès à Internet** — confirmé :
```bash
curl -v https://acme-v02.api.letsencrypt.org/directory
```
→ réponse JSON complète, sans souci, depuis l'hôte directement.

**Le réseau Docker n'est pas marqué "internal" par erreur** — écarté :
```bash
docker network inspect traefik-public --format '{{json .Internal}}'
```
```
false
```

**Test isolé depuis un conteneur, sans Traefik** :
```bash
docker run --rm --network traefik-public curlimages/curl -v https://acme-v02.api.letsencrypt.org/directory
```
```
Trying [2606:4700:...]:443...
Immediate connect fail: Network unreachable   (IPv6, normal — pas configuré)
Trying 172.65.32.248:443...
```
→ reste bloqué indéfiniment sur la tentative IPv4, jusqu'à interruption
manuelle (`Ctrl+C`). Confirme : le problème touche spécifiquement le
trafic sortant **des conteneurs**, pas de l'hôte.

**Vérification NAT/iptables** (tout semblait correct, mais vérifié quand
même) :
```bash
sysctl net.ipv4.ip_forward          # = 1, correct
grep DEFAULT_FORWARD_POLICY /etc/default/ufw   # = "DROP" (normal, ufw gère ça)
sudo iptables -t nat -L POSTROUTING -n -v       # règle MASQUERADE présente, paquets comptés
sudo iptables -L FORWARD -n -v                  # chaînes DOCKER-USER/DOCKER-FORWARD référencées
sudo iptables -L DOCKER-USER -n -v              # vide, pas de blocage custom
```

**Preuve décisive avec `conntrack`** — le paquet part, mais ne revient
jamais :
```bash
# Terminal 1 : relancer le test
docker run --rm --network traefik-public curlimages/curl -m 15 -v https://acme-v02.api.letsencrypt.org/directory
# Terminal 2, pendant que ça tourne :
sudo conntrack -L | grep 172.65.32.248
```
```
tcp 6 46 SYN_SENT src=172.18.0.4 dst=172.65.32.248 sport=44008 dport=443
[UNREPLIED] src=172.65.32.248 dst=137.74.160.17 sport=443 dport=44008
```
Le SYN part avec la bonne adresse source traduite (NAT correct), mais
**aucune réponse n'est jamais vue** — ni un problème de routage, ni de
NAT local : quelque chose bloque le retour, hors du VPS lui-même ou entre
son interface et le noyau.

```bash
ip route show
```
→ une seule route par défaut, cohérente, rien d'anormal.

### 3. Test définitif : désactiver ufw entièrement

```bash
sudo ufw disable
docker run --rm --network traefik-public curlimages/curl -m 10 -v https://acme-v02.api.letsencrypt.org/directory
```
```
curl: (28) Connection timed out after 10003 milliseconds
```
**Toujours en échec, même sans ufw du tout.** Ça élimine ufw et tout
conflit iptables-legacy/nftables local avec certitude.
```bash
sudo ufw enable
```
(réactivé immédiatement après le test)

### 4. La vraie cause : l'Edge Network Firewall OVH (ajouté en Phase 4)

Rappel d'un détail affiché par OVH lui-même, lu sans en tirer toutes les
conséquences au moment de la Phase 4 :
> *"l'état des sessions TCP (TCP established) fait référence à des
> indicateurs de protocole TCP spécifiques, car l'Edge Network Firewall
> ne trace pas les sessions TCP."*

Autrement dit : ce firewall n'est **pas stateful**. Il ne peut pas
distinguer "un paquet retour légitime d'une connexion qu'on a nous-mêmes
initiée" d'un paquet entrant non sollicité. Nos 3 règles n'autorisant que
22/80/443 en **entrée**, le retour d'une connexion sortante (arrivant sur
un port éphémère aléatoire) était traité comme du trafic non autorisé et
silencieusement rejeté — quelle que soit la présence ou non d'une règle
de refus explicite, dès que le firewall est **actif**.

Test de confirmation :
```
Manager OVH → Edge Network Firewall → toggle "Désactivé"
```
```bash
docker run --rm --network traefik-public curlimages/curl -m 10 -v https://acme-v02.api.letsencrypt.org/directory
```
→ **réussi**, réponse JSON complète de Let's Encrypt.

### 5. Décision d'architecture

**Edge Network Firewall OVH désactivé définitivement.** La protection
réseau repose entièrement sur ufw + fail2ban (stateful, déjà validés en
Phase 4), qui gèrent correctement cette distinction retour/entrant.

### 6. Validation finale

```bash
docker rm -f test-whoami
docker run -d --name test-whoami --network traefik-public \
  --label "traefik.enable=true" \
  --label "traefik.http.routers.whoami.rule=Host(\`mastermanager.jyptech.io\`)" \
  --label "traefik.http.routers.whoami.entrypoints=websecure" \
  --label "traefik.http.routers.whoami.tls.certresolver=letsencrypt" \
  traefik/whoami
sleep 15
curl -I https://mastermanager.jyptech.io
```
```
HTTP/2 200
content-type: text/plain; charset=utf-8
```
Confirmé également sur `dev.mastermanager.jyptech.io` avec un second
conteneur de test — mécanisme générique, pas une coïncidence du premier
essai. Conteneurs de test supprimés après validation.

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| Zone DNS PlanetHoster introuvable | Mauvais chemin dans l'interface (bouton "Gérer DNS" ≠ bon accès) | Support : Domaines → Gestions de domaines → cliquer sur le nom de domaine directement |
| Traefik boucle sur des erreurs `client version 1.24 is too old` | Docker Engine 29 exige API ≥ 1.40 ; client Docker interne de Traefik v3.3 codé en dur sur 1.24 | Passer à `traefik:v3.6` (fix officiel) |
| `SSL certificate problem: self-signed certificate` persistant après le fix Traefik | Edge Network Firewall OVH non-stateful : bloque tout retour de connexion sortante (Let's Encrypt, apt...) dès qu'il est actif, quelles que soient les règles | Désactiver définitivement l'Edge Network Firewall, ufw+fail2ban suffisent |

## Fichiers produits
- `roles/traefik/tasks/main.yml`
- `roles/traefik/templates/traefik.yml.j2`
- `roles/traefik/templates/docker-compose.yml.j2` (image `traefik:v3.6`)
- `playbooks/07_traefik.yml`
- `inventory/group_vars/vps.yml` (`acme_email`)

## Leçon la plus importante de cette phase
**Une couche de sécurité supplémentaire n'est un vrai bénéfice que si
elle comprend la notion de connexion établie.** Un firewall non-stateful,
même bien intentionné, peut casser silencieusement tout le trafic
sortant d'un serveur — et le symptôme observé (un certificat qui ne
s'obtient jamais) n'a, à première vue, aucun rapport évident avec un
firewall configuré des semaines plus tôt pour une tout autre raison.
Face à un problème réseau qui résiste aux vérifications locales
classiques (MTU, NAT, ufw), remonter méthodiquement **toutes** les
couches, y compris celles ajoutées bien avant et déjà "validées" à
l'époque, est ce qui a permis de trouver la vraie cause.
