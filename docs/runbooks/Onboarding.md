# Runbook — Onboarding d'un nouveau membre de l'équipe

## Avant de commencer

Demander à la personne, **jamais générer à sa place** :
- Son nom d'utilisateur GitHub
- Sa clé publique SSH, générée par elle-même :
  ```bash
  ssh-keygen -t ed25519 -C "<prenom>-vps-admin" -f ~/.ssh/id_ed25519_vps
  cat ~/.ssh/id_ed25519_vps.pub
  ```

## 1. GitHub

```
Organisation jyptech-solutions → Settings → People → Invite member
```
Rôle : `Member` par défaut (voir journal Phase 8 pour la réflexion sur
les cas où un rôle `Owner` a été choisi à la place, et pourquoi c'est un
choix à ne pas prendre à la légère).

## 2. VPS — compléter les variables

Dans `inventory/group_vars/vps.yml`, ajouter une entrée (ou compléter un
placeholder existant si le compte a déjà été créé à l'avance) :
```yaml
users:
  - username: <prenom>
    full_name: "<Prénom> - Développeur"
    group: dev-restricted   # ou admin, selon le rôle voulu
    ssh_public_key: "<sa clé publique>"
    initial_password: "<généré via: openssl rand -base64 16>"
```

## 3. Déployer

```bash
cd ~/vps-management-tool
ansible-playbook playbooks/site.yml --tags users -K
```

## 4. Transmettre les accès — jamais en clair dans un message permanent

- La clé privée reste **chez la personne**, jamais transmise par vous
- Le mot de passe initial : de vive voix, ou via un lien à usage unique
  qui expire après lecture

## 5. Procédure à transmettre pour la première connexion

```
ssh -i ~/.ssh/ta_cle_privee <prenom>@<IP_VPS>
passwd              # change immédiatement le mot de passe temporaire
id                   # vérifier les groupes attendus
sudo -l              # dev-restricted : 2 commandes docker, jamais "ALL"
docker ps
```

## 6. Vérification côté admin

```bash
ansible all -m command -a "id <prenom>" -b -K
ssh -i ~/.ssh/id_ed25519_vps <prenom>@<IP_VPS> "sudo -l"
```

## Pour aller plus loin

Voir `docs/journal/02-comptes-utilisateurs.md` et
`docs/journal/13-onboarding-jean.md` pour le détail complet, y compris
les deux bugs déjà rencontrés (chemin des rôles Ansible, agent SSH vide
dans un nouveau terminal).