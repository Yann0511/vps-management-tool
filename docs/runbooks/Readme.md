# Runbooks — Infrastructure Mastermanager

Guides courts et directement actionnables — pas de récit, juste la
procédure à suivre. Pour le "pourquoi" derrière chaque décision ou
chaque piège mentionné, voir `docs/journal/`.

| Runbook | Quand l'utiliser |
|---|---|
| [`nouveau-vps.md`](nouveau-vps.md) | Déployer cette même architecture sur un nouveau VPS/projet |
| [`onboarding.md`](onboarding.md) | Un nouveau membre rejoint l'équipe |
| [`offboarding.md`](offboarding.md) | Quelqu'un quitte l'équipe — révocation d'accès |
| [`incident.md`](incident.md) | Le service ne répond plus |
| [`rollback.md`](rollback.md) | Un déploiement casse la prod |
| [`restauration-sauvegarde.md`](restauration-sauvegarde.md) | Restaurer des données depuis une sauvegarde restic |

`playbooks/site.yml` (à la racine du dépôt `vps-management-tool`) est le
playbook unique référencé par `nouveau-vps.md`.