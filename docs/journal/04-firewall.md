# Phase 4 — Firewall (ufw + fail2ban)

## Objectif
Ne laisser passer que le strict nécessaire (SSH, HTTP, HTTPS) au niveau
réseau, et bannir automatiquement les IP qui multiplient les tentatives
suspectes.

## Prérequis
- Phase 3 validée (connexion SSH par clé via `yann` confirmée)

## Chronologie détaillée

### 1. Construction du rôle `firewall`

Ordre des tâches volontairement strict — la règle SSH est **toujours**
ajoutée avant le passage en "deny by default" et avant l'activation
d'ufw, pour ne jamais risquer de se couper l'accès en plein déploiement :

```yaml
- community.general.ufw: {rule: limit, port: "22", proto: tcp}
- community.general.ufw: {rule: allow, port: "80", proto: tcp}
- community.general.ufw: {rule: allow, port: "443", proto: tcp}
- community.general.ufw: {direction: incoming, policy: deny}
- community.general.ufw: {direction: outgoing, policy: allow}
- community.general.ufw: {state: enabled}
```

Configuration fail2ban (`jail.local`) : `bantime = 3600`,
`findtime = 600`, `maxretry = 4`, jail `sshd` activé.

### 2. Déploiement — succès du premier coup

```bash
ansible-playbook playbooks/04_firewall.yml -K
ansible all -m command -a "ufw status verbose" -b -K
```
```
Status: active
22/tcp                     LIMIT IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
(+ les 3 mêmes en IPv6)
```
```bash
ansible all -m command -a "fail2ban-client status sshd" -b -K
```
```
Currently banned: 1
Banned IP list:   195.178.110.30
```
Validation particulièrement parlante : fail2ban avait **déjà** banni une
IP réelle au moment du premier contrôle, quelques minutes après
l'activation — preuve concrète que la protection fonctionne, pas
seulement en théorie.

### 3. Edge Network Firewall OVH — couche complémentaire, avec un piège découvert plus tard

Configuration manuelle (impossible à automatiser via Ansible, c'est une
fonctionnalité réseau OVH, en dehors du VPS) :
- 3 règles "Autoriser" (TCP 22, 80, 443)
- 1 règle "Refuser" (IPv4, priorité la plus haute) — **ajoutée seulement
  après qu'OVH a lui-même averti** : *"Nous n'avons détecté que des règles
  Accepter et aucune règle Refuser, donc aucun trafic ne sera bloqué"*

Point de clarification pendant la configuration : le champ **"Port
source"** doit toujours rester vide/`Any` — c'est le port aléatoire côté
client, jamais à filtrer. Seul le **"Port de destination"** compte.

Détail découvert important : **l'Edge Network Firewall ne prend pas en
charge IPv6** (limitation documentée par OVH, pas un oubli) — compensé
par les règles ufw, déjà actives séparément en IPv4 et IPv6.

> ⚠️ Cette configuration a semblé fonctionner à ce stade (test `nc` sur
> les ports 22/80/443/3306 concluant), mais s'est révélée **casser tout le
> trafic sortant du VPS** (mises à jour, Let's Encrypt...) une fois
> Traefik mis en place. Diagnostic complet et décision finale (abandon de
> l'Edge Network Firewall) documentés dans le journal de la **Phase 7**.

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| Aucun (à ce stade) | — | — |
| *(à réconcilier avec la Phase 7)* Trafic sortant cassé | Edge Network Firewall OVH non-stateful (ne trace pas les sessions établies) | Voir journal Phase 7 |

## Fichiers produits
- `roles/firewall/tasks/main.yml`
- `roles/firewall/templates/jail.local.j2`
- `playbooks/04_firewall.yml`

## Leçon la plus importante de cette phase
Toujours **ordonner** les tâches d'un firewall pour qu'une règle
d'autorisation explicite (SSH) soit posée avant tout passage en refus par
défaut — jamais l'inverse, même dans un playbook automatisé qu'on pense
"sûr". Deuxième leçon, confirmée seulement en Phase 7 : une couche de
sécurité supplémentaire n'est un vrai bénéfice que si elle est
**compatible** avec le reste de l'architecture — sinon elle ajoute un
risque au lieu d'en retirer un.
