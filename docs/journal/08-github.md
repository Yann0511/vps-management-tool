# Phase 8 — Organisation GitHub + protection des branches

## Objectif
Que le code appartienne à l'entreprise, pas à une personne, avec une
stratégie de branches qui protège `production` d'un push direct
accidentel.

## Prérequis
- Aucun côté VPS — cette phase est entièrement côté GitHub.

## Chronologie détaillée

### 1. Clarification préalable : quel compte GitHub pour quoi ?

Question de départ : fallait-il créer un compte GitHub avec l'email de
l'entreprise, "qui serait configuré sur le VPS" ?

**Clarification apportée** : le VPS n'a **jamais** besoin d'un compte
GitHub personnel — seulement, plus tard (Phase 9), d'un token à portée
restreinte pour télécharger des images depuis GHCR. Un compte GitHub sert
à *écrire* du code, pas à *déployer*.

### 2. Écarté : un compte GitHub partagé "entreprise"

L'intention initiale était de créer un compte avec
`jyptechsolutions@gmail.com`, pensé comme filet en cas de perte du nom de
domaine. Problème identifié : un compte **partagé** entre plusieurs
personnes recrée exactement le problème du compte `debian` qu'on a
passé la Phase 3 à éliminer — pas de traçabilité, un seul point de
défaillance, personne d'identifiable en cas de souci.

**Solution retenue : une Organisation GitHub**, pas un compte utilisateur.
Les repos appartiennent à l'organisation ; des comptes **personnels**
(déjà existants, jamais un nouveau compte partagé) y ont des rôles.
`jyptechsolutions@gmail.com` reste utile comme email de contact/facturation
de l'organisation — usage légitime, différent d'un compte de connexion.

### 3. Création de l'organisation

- Nom : `jyptech-solutions`
- Owners : Yann **et** Précieux dès la création (jamais un seul point de
  défaillance humain, même pour le rôle le plus élevé)
- 2FA obligatoire pour tous les membres (Settings → Authentication security)
- Permissions par défaut : "No permission" (Settings → Member privileges)
  — personne n'a accès à rien tant que ce n'est pas explicitement accordé

### 4. Transfert du repo existant

Le repo `mastermanager` existait déjà sous le compte personnel de Yann.
```
Repo → Settings → Danger Zone → Transfer ownership → jyptech-solutions
```
Historique complet conservé (commits, issues, PR, tags). Points vérifiés
après transfert :
- Remote Git à mettre à jour chez chaque développeur :
  ```bash
  git remote set-url origin https://github.com/jyptech-solutions/mastermanager.git
  ```
- Les accès individuels ne se transfèrent **pas** automatiquement — gérés
  ensuite via une équipe plutôt que des accès un par un.

### 5. Clarification annexe : "Projects" GitHub

Question posée : le repo doit-il être "dans un projet" ? Clarifié qu'un
**Project** GitHub est un tableau Kanban (gestion de tâches), pas un
conteneur de repo — un repo n'est jamais "dans" un projet. Décision :
différé, pas nécessaire pour un seul repo actif.

### 6. Stratégie de branches

Le repo ne contenait que `main`. Toutes les étapes suivantes réalisées
**via l'interface web** (pas de clone local disponible à ce moment) :

1. **Renommer `main` en `develop`** : Settings → General → Default branch
   → icône crayon → renommer → confirmer
2. **Créer `production` depuis `develop`** : sélecteur de branche →
   taper "production" → "Create branch: production from 'develop'"
3. **CODEOWNERS** : `.github/CODEOWNERS` créé via "Add file", contenu
   `* @Yann0511` (seul Yann comme approbateur obligatoire sur `production`
   à ce stade)
4. **Protection de `production`** : Require PR + Require approvals (1) +
   Require review from Code Owners + Require conversation resolution +
   Do not allow bypassing
5. **Protection de `develop`** : Require PR uniquement (pas d'approbation
   obligatoire — garder la vélocité au quotidien)

### 7. Découverte : les règles ne sont pas réellement appliquées

Message affiché par GitHub après configuration :
```
Your protected branch rules for your branch won't be enforced on this
private repository until you upgrade your organization account to a
GitHub Team or Enterprise account.
```
**Cause** : sur le plan **Free** d'une organisation, les règles de
protection de branche ne sont **appliquées que sur les dépôts publics**.
Sur un dépôt privé, elles sont acceptées et affichées par l'interface,
mais **ne bloquent rien en pratique**.

Recherche effectuée pour confirmer précisément (plutôt que de deviner sur
un sujet de tarification) : upgrade GitHub Team ≈ 4 $/utilisateur/mois.

### 8. Décision assumée : reporter l'upgrade

Deux options présentées : upgrader immédiatement (~8-12 $/mois pour
l'équipe), ou continuer avec une discipline d'équipe (PR systématique par
convention, sans blocage technique réel) en attendant. **Décision prise :
reporter**, risque documenté consciemment plutôt qu'ignoré — à
réévaluer avant un vrai incident ou une montée en charge.

## Bugs rencontrés — récapitulatif

| Symptôme | Cause réelle | Correction / décision |
|---|---|---|
| Règles de protection de branche configurées mais sans effet réel | Plan Free d'une organisation : protection de branche non appliquée sur dépôt privé | Reporté consciemment (upgrade Team possible plus tard, ~8-12$/mois) |

## Fichiers produits (côté GitHub, pas dans `vps-management-tool`)
- Organisation `jyptech-solutions` (2FA obligatoire, permissions par défaut restreintes)
- `.github/CODEOWNERS` dans le repo `mastermanager`
- Branches `develop` (par défaut) et `production` (protégée, non appliquée à ce stade)

## Leçon la plus importante de cette phase
**Un compte partagé, même "juste pour l'organisation", recrée toujours le
même problème qu'un compte serveur partagé** — la solution native de la
plateforme (ici, une Organisation avec plusieurs Owners) existe
précisément pour éviter ce piège, encore faut-il y penser avant de créer
un compte de circonstance. Deuxième leçon : **une fonctionnalité de
sécurité configurée ne veut pas dire une fonctionnalité active** — toujours
vérifier qu'une règle de protection produit un vrai blocage, pas
seulement une case cochée dans une interface.
