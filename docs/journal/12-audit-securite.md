# Phase 12 — Tests de sécurité

> Cette phase a permis de trouver une **vraie vulnérabilité active**,
> pas juste de cocher des cases — à lire attentivement, c'est la
> confirmation la plus concrète de l'intérêt de cette démarche.

## Objectif
Vérifier concrètement, de l'extérieur et de l'intérieur, que tout ce qui
a été configuré depuis la Phase 3 fonctionne encore réellement — pas
juste "configuré un jour", mais "toujours vrai aujourd'hui".

## Prérequis
- Toutes les phases précédentes validées.

## Chronologie détaillée

### 1. Scan de ports externe

Un VPS ne peut pas juger correctement son propre pare-feu de l'extérieur
— test lancé depuis la machine de Yann (WSL), pas depuis le VPS :
```bash
sudo apt install -y nmap
nmap -Pn 137.74.160.17
```
```
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https
Not shown: 997 filtered tcp ports (no-response)
```
Exactement ce qui était attendu.

### 2. Rôle Ansible d'audit — strictement lecture seule

Aucune tâche de `roles/security_audit` ne modifie le serveur — chacune
vérifie et affiche, jamais ne corrige (la correction, si besoin, se fait
via le rôle concerné, jamais dans l'audit lui-même). Points vérifiés :
config SSH effective (`sshd -T`), comptes existants, contenu des fichiers
sudoers, statut ufw/fail2ban, ports en écoute, permissions des fichiers
sensibles, règles auditd, ports Docker publiés.

### 3. Exécution

```bash
ansible-playbook playbooks/15_security_audit.yml -K 2>&1 | tee audit-$(date +%Y%m%d).log
```
`ok=27`, tout conforme à l'exception de deux points.

### 4. Découverte n°1 : `debian` a toujours un mot de passe actif

```bash
passwd -S debian
```
```
debian P 2026-08-02 0 99999 7 -1
```
Le `P` signifie *"Password set"*, pas verrouillé — malgré le blocage SSH
(`AllowGroups`) déjà actif depuis la Phase 3. Point volontairement laissé
en suspens à l'époque ("à verrouiller une fois Jean confirmé"), oublié
depuis.

### 5. Découverte n°2 : un fichier sudoers inconnu, contenant une vraie faille

```bash
ls -1 /etc/sudoers.d/
```
```
10-admin
20-dev-restricted
90-cloud-init-users     ← celui-ci n'a jamais été créé par nous
README
```
```bash
sudo cat /etc/sudoers.d/90-cloud-init-users
```
```
# Created by cloud-init v. 25.1.4 on Mon, 11 May 2026 09:23:58 +0000
# User rules for debian
debian ALL=(ALL) NOPASSWD:ALL
```
**Vulnérabilité réelle** : le compte `debian` avait un accès **sudo
complet, sans mot de passe**, actif depuis le tout premier jour (résidu
du provisioning initial d'OVH, jamais nettoyé). Le blocage SSH de la
Phase 3 empêchait d'en abuser **à distance**, mais quiconque aurait
obtenu un accès à ce compte par un autre moyen (session oubliée, accès
physique/KVM, faille dans un service tournant sous cet utilisateur)
aurait immédiatement eu un accès root total, sans même avoir besoin d'un
mot de passe.

### 6. Correction — trois couches de neutralisation indépendantes

```bash
sudo rm /etc/sudoers.d/90-cloud-init-users
sudo usermod -L debian
```
Vérification :
```bash
sudo -l -U debian
```
```
User debian is not allowed to run sudo on vps-e3e022dc.
```
Le compte `debian` est désormais neutralisé sur trois plans
indépendants : accès SSH bloqué (`AllowGroups`, Phase 3), mot de passe
verrouillé (`usermod -L`), et plus aucun droit sudo (fichier supprimé).

### 7. Vérification ciblée des ports sensibles

```bash
nmap -Pn -p 19999,3306,6379,33060 137.74.160.17
```
```
3306/tcp  filtered mysql
6379/tcp  filtered redis
19999/tcp filtered dnp-sec
33060/tcp filtered mysqlx
```
Tous injoignables depuis l'extérieur, malgré leur présence dans
`docker ps` (non publiés vers l'hôte — accès réseau Docker interne
uniquement, confirmé cohérent entre l'intérieur et l'extérieur).

### 8. Deux observations mineures, sans action nécessaire

- `netflow-plugin` et `otel-plugin` visibles dans les ports en écoute :
  agents de supervision réseau fournis par défaut par OVH sur ce type de
  VPS, bloqués par la politique `deny` par défaut d'ufw.
- Permissions `640` sur les `.env` (groupe `docker`) : techniquement
  lisible par Précieux/Jean, mais sans changement réel de surface de
  risque — l'appartenance au groupe `docker` équivaut déjà à un accès
  root complet (documenté depuis la Phase 2).

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction |
|---|---|---|
| Compte `debian` toujours actif (`passwd -S` = `P`) | Verrouillage du mot de passe oublié depuis la Phase 3 | `usermod -L debian` |
| `debian ALL=(ALL) NOPASSWD:ALL` dans un fichier sudoers inconnu | Résidu du provisioning cloud-init initial d'OVH, jamais audité jusqu'ici | Suppression du fichier `90-cloud-init-users` |

## Fichiers produits
- `roles/security_audit/tasks/main.yml`
- `playbooks/15_security_audit.yml`

## Leçon la plus importante de cette phase
**Un fichier "généré automatiquement" par un hébergeur n'est pas
synonyme de "sans danger"** — il faut en lire le **contenu**, pas
seulement constater sa présence. C'est exactement ce qu'un audit
externe payant aurait facturé pour trouver, découvert ici gratuitement
en suivant la méthode : ne jamais supposer qu'un résidu de provisioning
est inoffensif sans l'avoir vérifié soi-même.
