# Phase 13 — Onboarding de Jean

## Objectif
Finaliser l'accès du dernier membre de l'équipe, côté VPS et côté GitHub
— son compte Linux existait déjà depuis la Phase 2 (groupe
`dev-restricted`), mais avec une clé placeholder, jamais réelle.

## Prérequis
- Phase 2 validée (structure de comptes en place)
- Le nom d'utilisateur GitHub de Jean, et sa clé publique SSH (générée
  par lui-même, jamais par quelqu'un d'autre)

## Chronologie détaillée

### 1. Décision côté GitHub, actée consciemment

Jean a été ajouté comme **Owner** de l'organisation `jyptech-solutions` —
au même niveau que Yann et Précieux, pas en `Member` restreint. Point
soulevé explicitement : ça lui donne les mêmes droits que les deux autres
Owners (suppression de dépôts, gestion de la facturation, retrait
d'autres membres) — contraire au principe de moindre privilège appliqué
partout ailleurs dans ce projet, mais **choix assumé par l'équipe**, pas
un oubli.

### 2. Mise à jour du fichier de secrets

```bash
nano inventory/group_vars/vps.yml
```
Remplacement du placeholder de Jean par sa vraie clé publique :
```yaml
  - username: jean
    full_name: "Jean - Développeur"
    group: dev-restricted
    ssh_public_key: "ssh-ed25519 AAAA... jean-vps-admin"
```

### 3. Déploiement

```bash
ansible-playbook playbooks/02_users.yml -K
ansible all -m command -a "cat /home/jean/.ssh/authorized_keys" -b -K
```

### 4. Incident mineur, non résolu en profondeur mais sans conséquence

Signalé en cours de route : le placeholder du fichier local semblait
vide plutôt que contenir le texte `PLACEHOLDER_...`, ce qui aurait pu
contourner la protection Ansible (`when: 'PLACEHOLDER' not in ...` ne
filtre pas une chaîne vide de la même façon). Cause exacte non
formellement établie (probablement une manipulation manuelle du fichier
plutôt qu'un écrasement par une archive téléchargée — les zips excluent
systématiquement ce fichier depuis la Phase 6). Vérification faite que
la vraie clé était bien présente dans `authorized_keys` malgré tout —
accepté tel quel plutôt que creuser davantage, la clé réelle étant
confirmée fonctionnelle.

### 5. Mot de passe temporaire, sans repasser par `debian`

Différence notable avec l'onboarding de Précieux (Phase 2) : à ce stade,
`debian` était déjà bloqué (SSH depuis la Phase 3, verrouillé
définitivement en Phase 12) — tout est passé par le compte `yann`,
disposant déjà de tous les droits nécessaires :
```bash
ssh -i ~/.ssh/id_ed25519_vps -o IdentitiesOnly=yes yann@137.74.160.17
sudo passwd jean
sudo chage -d 0 jean
```

### 6. Procédure transmise à Jean pour sa première connexion

```
ssh -i ~/.ssh/sa_cle_privee jean@137.74.160.17
passwd
id
sudo -l       # doit lister uniquement 2 commandes docker, jamais "ALL"
docker ps
```

## Bugs rencontrés — récapitulatif

| Symptôme | Cause probable | Correction |
|---|---|---|
| Placeholder de Jean apparu vide dans le fichier local | Manipulation manuelle du fichier, pas un écrasement par archive (déjà exclue systématiquement) | Non creusé formellement — vraie clé confirmée présente malgré tout |

## Fichiers produits
- `inventory/group_vars/vps.yml` (clé réelle de Jean)

## Leçon la plus importante de cette phase
Un compte "déjà préparé à l'avance" (structure créée en Phase 2, bien
avant que la personne soit prête à rejoindre) rend l'onboarding final
très rapide — la vraie charge de travail (décider du modèle de droits,
construire les rôles Ansible, tester la procédure) avait déjà été faite
une fois pour toutes, dès le premier membre de l'équipe.
