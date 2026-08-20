# Phase 5 — Mises à jour automatiques + audit logging

## Objectif
Patcher automatiquement les failles de sécurité Debian sans intervention
manuelle, et garder une trace immuable de toute modification touchant
l'identité des comptes, sudo, ou la configuration SSH/firewall.

## Prérequis
- Phase 4 validée.

## Chronologie détaillée

### 1. Choix assumé : pas de redémarrage automatique

Sur un serveur qui traite des flux financiers réels, un redémarrage
automatique non planifié pourrait interrompre un calcul de commissions ou
un import en cours. Décision prise avant même de coder le rôle :
`unattended-upgrades` **applique** les correctifs de sécurité
automatiquement, mais ne **redémarre jamais** tout seul — un script
`cron.daily` se contente de signaler (via `/etc/motd` + `logger`) qu'un
redémarrage est nécessaire, laissant la décision du moment à l'humain.

### 2. Construction du rôle `unattended_upgrades`

Fichier clé — `Origins-Pattern` restreint explicitement aux paquets de
sécurité, pas aux mises à jour générales :
```
Unattended-Upgrade::Origins-Pattern {
    "origin=Debian,codename=${distro_codename},label=Debian-Security";
    "origin=Debian,codename=${distro_codename}-security,label=Debian-Security";
};
Unattended-Upgrade::Automatic-Reboot "false";
```

### 3. Construction du rôle `auditd`

Règles volontairement **ciblées**, pas exhaustives — une journalisation
trop large devient du bruit que personne ne relit jamais :
```
-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/gshadow -p wa -k identity
-w /etc/sudoers -p wa -k sudoers
-w /etc/sudoers.d -p wa -k sudoers
-w /etc/ssh/sshd_config -p wa -k sshd_config
-w /etc/ssh/sshd_config.d -p wa -k sshd_config
-w /etc/ufw -p wa -k firewall
```
Rechargement via `augenrules --load` plutôt qu'un redémarrage du service
— recharge les règles dans le noyau sans jamais interrompre la
journalisation, même momentanément.

### 4. Déploiement — succès du premier coup, validation immédiate

```bash
ansible-playbook playbooks/05_updates_audit.yml -K
ansible all -m command -a "auditctl -l" -b -K
```
```
-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/gshadow -p wa -k identity
-w /etc/sudoers -p wa -k sudoers
-w /etc/sudoers.d -p wa -k sudoers
-w /etc/ssh/sshd_config -p wa -k sshd_config
-w /etc/ssh/sshd_config.d -p wa -k sshd_config
-w /etc/ufw -p wa -k firewall
```
Les 8 règles présentes, exactement comme configuré.

```bash
ansible all -m command -a "unattended-upgrade --dry-run --debug" -b -K
```
Résultat clé, dans les logs : un paquet plus récent existait bien
(`libpython3.13-minimal`, venant de `stable-updates`, une mise à jour
générale non-sécurité), mais le dry-run l'a explicitement **écarté**,
confirmant que le filtrage `Origins-Pattern` fonctionne exactement comme
voulu — patcher la sécurité, ignorer le reste.

### 5. Petit oubli de commande, sans conséquence

Première tentative de vérification :
```bash
ansible all -m command -a "unattended-upgrade --dry-run --debug" -b | tail -20
```
```
[ERROR]: Task failed: Missing sudo password
```
Le `-K` avait été oublié dans cette commande précise (pas dans le
playbook lui-même). Deuxième point : `-K` doit se placer avant le `|`,
il appartient à `ansible`, pas à `tail` :
```bash
ansible all -m command -a "unattended-upgrade --dry-run --debug" -b -K | tail -20
```

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| `Missing sudo password` | `-K` oublié dans la commande de vérification (pas le playbook) | Ajouter `-K`, toujours avant un éventuel `\|` |

## Fichiers produits
- `roles/unattended_upgrades/tasks/main.yml`
- `roles/unattended_upgrades/templates/20auto-upgrades.j2`
- `roles/unattended_upgrades/templates/51unattended-upgrades-lnb.j2`
- `roles/unattended_upgrades/templates/check-reboot-required.sh.j2`
- `roles/auditd/tasks/main.yml`
- `roles/auditd/templates/99-lnb.rules.j2`
- `roles/auditd/handlers/main.yml`
- `playbooks/05_updates_audit.yml`

## Leçon la plus importante de cette phase
Un audit logging utile est un audit logging **ciblé** — 8 règles précises
qu'on peut vraiment consulter en cas d'incident valent mieux que des
centaines de règles génériques noyées dans le bruit. Deuxième leçon,
plus anecdotique : `sudo`/`-K` se place toujours avant un pipe (`|`),
jamais après.
