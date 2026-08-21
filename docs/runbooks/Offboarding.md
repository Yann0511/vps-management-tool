# Runbook — Offboarding (révocation d'accès)

> ⚠️ Point de sécurité important : verrouiller le **mot de passe** d'un
> compte (`usermod -L`) ne suffit **pas** à couper son accès SSH —
> l'authentification par clé continue de fonctionner même avec un mot de
> passe verrouillé. Le vrai coupe-circuit, c'est de vider
> `authorized_keys`. Toujours faire les deux.

## 1. Action immédiate (à faire dans les minutes qui suivent la décision)

Depuis un compte admin déjà actif :
```bash
ssh -i ~/.ssh/id_ed25519_vps yann@<IP_VPS>

# Coupe l'accès SSH immédiatement (le vrai coupe-circuit)
sudo bash -c ': > /home/<username>/.ssh/authorized_keys'

# Verrouille le mot de passe (défense en profondeur, coupe sudo)
sudo usermod -L <username>

# Retire tous les groupes à privilèges
sudo gpasswd -d <username> admin 2>/dev/null
sudo gpasswd -d <username> dev-restricted 2>/dev/null
sudo gpasswd -d <username> docker 2>/dev/null

# Empêche toute session interactive résiduelle
sudo chsh -s /usr/sbin/nologin <username>
```

## 2. Vérification immédiate

```bash
ssh -i ~/.ssh/ancienne_cle_de_la_personne <username>@<IP_VPS>
```
Doit échouer instantanément (`Permission denied`, aucune tentative de mot
de passe proposée).
```bash
sudo -l -U <username>
```
Doit confirmer l'absence de tout droit sudo.

## 3. GitHub

```
Organisation jyptech-solutions → Settings → People → ... → Remove from organization
```
Si la personne était listée dans `.github/CODEOWNERS`, la retirer aussi
(sinon une future PR sur `production` pourrait rester bloquée en
attendant une approbation qui ne viendra jamais).

⚠️ Si la personne était **Owner**, vérifier qu'il reste au moins un autre
Owner actif avant de la retirer (notre modèle en garde toujours au moins
deux, voir journal Phase 8).

## 4. Nettoyage déclaratif (pour que `site.yml` ne redéploie jamais rien par erreur)

Dans `inventory/group_vars/vps.yml`, ne pas juste supprimer la ligne —
la remplacer par une trace explicite :
```yaml
  - username: <username>
    full_name: "<Nom> - RÉVOQUÉ le <date>"
    group: dev-restricted
    ssh_public_key: "REVOQUE_NE_JAMAIS_REACTIVER"
    initial_password: "REVOQUE_NE_JAMAIS_REACTIVER"
```
(le préfixe différent de `PLACEHOLDER` est volontaire — un vrai
placeholder pourrait un jour être complété par erreur avec une vraie clé
si quelqu'un ne lit pas attentivement)

## 5. Décision : verrouiller ou supprimer le compte ?

**Recommandé : garder le compte verrouillé, ne pas le supprimer** — la
traçabilité auditd (Phase 5) référence les comptes par nom ; supprimer
un compte ayant eu une activité passée complique une investigation
future si besoin. Suppression complète (`userdel -r`) seulement après
une période de rétention décidée en équipe.

## 6. Rotation des secrets partagés, si applicable

Si la personne qui part avait généré elle-même un secret partagé pour
l'infrastructure (peu probable dans notre modèle — le token GHCR est lié
au compte personnel de Yann, pas à un compte quelconque), le régénérer
par précaution.

## Pour aller plus loin

Voir `docs/journal/03-durcissement-ssh.md` pour comprendre pourquoi
`AllowGroups` seul (sans vider `authorized_keys`) n'aurait pas suffi ici
— la logique est différente de celle qui a bloqué `debian`.