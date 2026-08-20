# Runbook — Nouveau VPS (même architecture que Mastermanager)

> Guide court et actionnable. Pour le "pourquoi" derrière chaque piège
> mentionné ici, voir `docs/journal/`.

## Ce que ce runbook automatise, et ce qu'il n'automatise pas

**Automatisé** (via `playbooks/site.yml`) : durcissement SSH, pare-feu,
mises à jour auto, audit logging, Docker, Traefik, compte de déploiement
CI, monitoring, sauvegardes.

**Jamais automatisé, volontairement** : commande du VPS, DNS, tout
secret réel (clés, tokens, mots de passe applicatifs), Dockerfiles et
`docker-compose.yml` propres à chaque nouveau projet applicatif.

⚠️ **Décision d'architecture à ne jamais reconsidérer sans relire le
journal Phase 7** : ne **jamais** activer l'Edge Network Firewall d'OVH.
Il a cassé tout le trafic sortant du VPS (non-stateful). ufw + fail2ban
suffisent.

---

## Avant de commencer — checklist de préparation

- [ ] VPS commandé chez OVH (Debian 13), IP notée
- [ ] Nom(s) de (sous-)domaine(s) décidé(s)
- [ ] Organisation GitHub existante (`jyptech-solutions`) ou nouveau repo
      à y créer
- [ ] Un compte Backblaze B2 (si sauvegardes prévues pour ce projet)

## Étape 1 — Poste de contrôle (une seule fois par machine admin)

```bash
wsl --install -d Debian
sudo apt update && sudo apt install -y ansible openssh-client git unzip
ssh-keygen -t ed25519 -C "<toi>-vps-admin" -f ~/.ssh/id_ed25519_vps
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_vps
git clone <url-du-repo-vps-management-tool>
```

## Étape 2 — Premier contact avec le VPS

1. Manager OVH → réinstallation → **Debian 13** + coller `cat ~/.ssh/id_ed25519_vps.pub`
   → **laisser la case "recevoir le mot de passe par email" DÉCOCHÉE
   activée** (recevoir le mot de passe) la première fois, comme filet de
   sécurité (voir journal Phase 1 si la clé est malgré tout refusée)
2. ⚠️ **Sur cette gamme de VPS OVH, le compte réel est `debian`, jamais
   `root`.** Ne pas perdre de temps à déboguer une connexion `root@` qui
   échouera toujours, quelle que soit la clé.
3. Dans `inventory/hosts.ini` :
   ```ini
   [vps:vars]
   ansible_user=debian
   ```
4. Test :
   ```bash
   ansible all -m ping
   ```

## Étape 3 — Préparer toutes les variables avant de lancer quoi que ce soit

Générer d'abord la clé du compte de déploiement CI (jamais celle d'un humain) :
```bash
ssh-keygen -t ed25519 -C "ci-deploy-<projet>" -f ~/.ssh/ci_deploy_<projet> -N ""
```

Dans `inventory/group_vars/vps.yml` :
```yaml
users:
  - username: <toi>
    full_name: "..."
    group: admin
    ssh_public_key: "<ta vraie clé>"
  # + une entrée par coéquipier, PLACEHOLDER si sa clé n'est pas encore reçue

projects:
  - name: <nom-du-projet>
    environments: [dev, prod]

acme_email: "admin@tondomaine.io"
uptime_kuma_domain: "status.tondomaine.io"
ci_deploy_public_key: "<contenu de ci_deploy_<projet>.pub>"
```

## Étape 4 — Créer les comptes AVANT de durcir SSH (ordre important)

⚠️ **Piège identifié en construisant ce runbook** : `site.yml` durcit SSH
(bloque `debian`) et crée les comptes dans la même exécution. Un compte
tout juste créé n'a pas de mot de passe local — et c'est `debian` qui
sert à le définir. Si on durcit SSH avant d'avoir fixé ce mot de passe,
on se retrouve bloqué (`debian` coupé, et le nouveau compte incapable de
faire un premier `sudo`). D'où ces **deux passages**, jamais un seul :

```bash
ansible-playbook playbooks/site.yml --tags users -K
```
Puis, **toujours via `debian`**, pendant qu'il fonctionne encore :
```bash
ssh -i ~/.ssh/id_ed25519_vps debian@<IP>
sudo passwd <toi>
exit
```
Vérifier que ton compte fonctionne :
```bash
ssh -i ~/.ssh/id_ed25519_vps <toi>@<IP>
sudo -l
```

## Étape 5 — Tout le reste, en une fois

```bash
ansible-playbook playbooks/site.yml -K
```

## Étape 6 — Basculer l'inventaire sur le compte nominatif

```ini
# inventory/hosts.ini
ansible_user=<toi>
```
```bash
ansible.cfg : remote_user = <toi>
```
À partir de maintenant, `debian` est bloqué (SSH + mot de passe verrouillé
+ sudo retiré si le nettoyage du résidu cloud-init a été fait — voir note
en bas de ce runbook).

## Étape 7 — DNS

Chez le registraire du domaine, créer les enregistrements A nécessaires
**et vérifier la propagation avant de continuer** :
```bash
dig +short <sous-domaine>.tondomaine.io
```
Doit retourner l'IP du VPS. Si `site.yml` a déjà tourné et que le DNS
n'était pas prêt à ce moment, Traefik n'aura pas pu obtenir de
certificat — relancer uniquement cette partie une fois le DNS propagé :
```bash
ansible-playbook playbooks/site.yml --tags traefik -K
```

## Étape 8 — GitHub (par nouveau projet)

1. Nouveau repo dans l'organisation existante `jyptech-solutions`
2. Renommer `main` → `develop`, créer `production` depuis `develop`
3. `.github/CODEOWNERS` : `* @<toi>`
4. Règles de protection sur les deux branches (non appliquées sur plan
   Free, décision déjà actée — voir journal Phase 8)
5. Secrets du repo (Settings → Secrets and variables → Actions → New
   repository secret) :

   | Name | Valeur |
   |---|---|
   | `VPS_HOST` | IP du VPS |
   | `VPS_SSH_USER` | `ci-deploy` |
   | `VPS_SSH_PRIVATE_KEY` | contenu complet de `~/.ssh/ci_deploy_<projet>` (BEGIN/END inclus) |

6. Dockerfiles + `docker-compose.yml` du nouveau projet : partir de ceux
   de Mastermanager comme modèle (`docker/php.Dockerfile`,
   `nginx.Dockerfile`, `docker-compose.yml`), adapter les networks au nom
   du nouveau projet
7. Workflows `.github/workflows/deploy.yml` (auto sur `develop`) et
   `deploy-prod.yml` (`workflow_dispatch` manuel — jamais automatique,
   voir journal Phase 9b pour pourquoi)

## Étape 9 — Secrets applicatifs, sur le VPS, jamais via Git

```bash
sudo mkdir -p /opt/apps/<projet>/dev /opt/apps/<projet>/prod
sudo nano /opt/apps/<projet>/dev/.env    # puis prod/.env, mots de passe différents
sudo chown ci-deploy:docker /opt/apps/<projet>/*/.env
sudo chmod 640 /opt/apps/<projet>/*/.env
```

Authentification GHCR (une fois, token classique `read:packages`) :
```bash
printf '%s' 'TOKEN' | ssh -i ~/.ssh/ci_deploy_<projet> ci-deploy@<IP> \
  "docker login ghcr.io -u <ton-username-github> --password-stdin"
```

## Étape 10 — Sauvegardes (si applicable)

⚠️ **Limitation connue** : `roles/backup` est aujourd'hui câblé
spécifiquement pour `mastermanager-prod`. Pour un nouveau projet, dupliquer
et adapter `roles/backup/templates/backup-mastermanager-prod.sh.j2` et la
tâche cron associée (nom de projet, chemin, tag restic) — pas encore
généralisé via la liste `projects`.

Bucket Backblaze dédié, clé scopée, `/etc/restic/<projet>-prod.env`
créé manuellement (voir journal Phase 11 pour le détail complet).

## Étape 11 — Validation finale

```bash
ansible-playbook playbooks/15_security_audit.yml -K 2>&1 | tee audit-$(date +%Y%m%d).log
nmap -Pn <IP>
```
Comparer avec les résultats attendus du journal Phase 12.

---

## Note : le résidu cloud-init trouvé en Phase 12

Sur cette gamme de VPS OVH, un fichier `/etc/sudoers.d/90-cloud-init-users`
donne à `debian` un sudo complet sans mot de passe — **résidu du
provisioning initial, pas quelque chose qu'on a créé**. Après l'étape 6
(bascule sur le compte nominatif), toujours vérifier sa présence et le
supprimer :
```bash
sudo cat /etc/sudoers.d/90-cloud-init-users   # si présent
sudo rm /etc/sudoers.d/90-cloud-init-users
sudo usermod -L debian
```
*(Pas encore automatisé dans un rôle Ansible — actuellement une étape
manuelle de ce runbook, découverte lors de l'audit Phase 12. Candidat
naturel pour devenir une tâche du rôle `ssh_hardening` si ce runbook est
utilisé plusieurs fois.)*
