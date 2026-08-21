# Runbook — Incident : le service ne répond plus

> Ordre volontaire : du moins invasif au plus invasif. Ne pas sauter
> d'étape, même sous pression — c'est justement là qu'on risque
> d'aggraver la situation.

## 1. Confirmer et cerner le périmètre — Uptime Kuma

```
https://status.jyptech.io
```
Quel(s) monitor(s) sont rouges ? Prod seule, dev seule, les deux ? Depuis
quand exactement (heure du premier échec) ?

## 2. Vue d'ensemble serveur — Netdata (tunnel SSH)

```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes -L 19999:localhost:19999 yann@<IP_VPS>
```
Puis `http://localhost:19999`. Vérifier dans l'ordre :
- **Disque** (`Storage`) — un disque plein casse tout silencieusement,
  cause la plus fréquente et la plus vite vérifiée
- **RAM** — un conteneur qui fuit peut tout ralentir
- **CPU** — pic anormal et soutenu ?

## 3. État des conteneurs

```bash
ssh -i ~/.ssh/id_ed25519_vps yann@<IP_VPS>
docker ps -a
```
Chercher : un conteneur `Exited`, ou `Restarting` en boucle (`Up X
seconds` qui ne progresse jamais).

## 4. Logs du conteneur en cause

```bash
docker logs <nom-du-conteneur> --tail 100
```
Lire le message d'erreur **littéralement** — la quasi-totalité des bugs
rencontrés pendant la construction de cette infrastructure (voir
`docs/journal/`) se sont résolus en lisant précisément ce qui était
écrit, pas en devinant.

## 5. Distinguer un problème réseau/DNS d'un problème applicatif

```bash
# Depuis le serveur lui-même :
curl -I https://mastermanager.jyptech.io
# Depuis l'extérieur (votre machine) :
curl -I https://mastermanager.jyptech.io
```
Si ça répond depuis le serveur mais pas depuis l'extérieur → suspecter
DNS, Traefik, ou le firewall (jamais l'application elle-même).

## 6. Espace disque — vérification directe

```bash
df -h
docker system df
```
Si plein : voir si de vieilles images/volumes inutilisés peuvent être
nettoyés (`docker system prune`, **jamais** `-a --volumes` sans réflexion
— ça supprimerait aussi des volumes de données actifs).

## 7. Suspicion de sécurité (accès non autorisé, modification suspecte)

```bash
sudo ausearch -k sudoers --start today
sudo ausearch -k identity --start today
journalctl -u ssh --since today
sudo fail2ban-client status sshd
```

## 8. Si un déploiement récent est probablement la cause

→ Passer directement au runbook `rollback.md`, ne pas chercher à
"réparer en avançant" sous pression si une version antérieure fonctionnait.

## 9. Si les données elles-mêmes semblent corrompues

→ Runbook `restauration-sauvegarde.md` — mais **jamais** en première
intention si seul le code a un bug (ça perdrait des données récentes
pour rien).

## Après résolution

Noter l'incident (cause, résolution, durée) — et si la cause n'était pas
déjà documentée dans `docs/journal/`, envisager d'y ajouter une entrée
pour que la prochaine personne qui rencontre le même symptôme n'ait pas
à repartir de zéro.