# Runbook — Rollback (un déploiement casse la prod)

## Principe

Chaque image construite par la CI garde son tag propre
(`production-<sha-du-commit>`) — revenir en arrière, c'est simplement
redéployer un tag antérieur, pas "annuler" quoi que ce soit. Aucune image
n'est jamais écrasée.

## 1. Identifier le dernier tag qui fonctionnait

```
Repo mastermanager → Actions → filtrer sur le workflow "Build and Deploy"
→ branche "production" → trouver le dernier run réussi AVANT le déploiement problématique
→ ouvrir le job "build" → étape "Déterminer le tag d'image" → copier le tag exact
```
⚠️ Copier **uniquement** la valeur (`production-<sha>`), jamais la ligne
brute `image_tag=production-<sha>` — piège déjà rencontré une fois (voir
`docs/journal/09b-cicd-premier-deploiement-prod.md`).

Alternative si les logs ne sont pas pratiques à consulter :
```bash
ssh -i ~/.ssh/id_ed25519_vps yann@<IP_VPS>
docker images | grep mastermanager-php
```
Liste les images encore présentes localement, avec leur tag.

## 2. Redéployer ce tag précédent

```
Repo → Actions → "Deploy to Production (manuel)" → Run workflow
→ branche : production
→ image_tag : <le tag identifié à l'étape 1>
→ Run workflow
```

## 3. Cas particulier — une migration de base de données est en cause

Si le déploiement problématique a exécuté une migration qui a modifié la
structure de la base (pas juste un bug de code), redéployer une image
plus ancienne **ne suffit pas** — le code plus ancien peut ne plus
correspondre à la nouvelle structure de table.

Dans ce cas précis, **avant** de redéployer l'ancien tag :
```bash
cd /opt/apps/mastermanager/prod
docker compose exec app php artisan migrate:status
```
Évaluer si un `migrate:rollback` ciblé est sûr (rare), ou s'il faut
passer par une restauration complète (`restauration-sauvegarde.md`) —
**demander un deuxième avis avant d'agir sur des données de production**,
ce n'est jamais une décision à prendre seul sous pression.

## 4. Vérification

```bash
curl -I https://mastermanager.jyptech.io
```
Et repasser par Uptime Kuma pour confirmer que le monitor repasse au
vert.

## 5. Après coup

Ne pas relancer le tag problématique tant que la cause exacte n'est pas
identifiée et corrigée sur `develop` — le re-tester d'abord sur
l'environnement dev avant de retenter en prod.