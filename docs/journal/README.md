# Journal de bord — Infrastructure Mastermanager

## Pourquoi ce journal existe

Ce dossier documente, **phase par phase et dans l'ordre chronologique réel**,
tout ce qui a été fait pour construire l'infrastructure de Mastermanager :
chaque commande tapée, chaque erreur rencontrée, comment elle a été
diagnostiquée, et pourquoi la correction retenue fonctionne.

L'objectif : que n'importe qui dans l'équipe (Précieux, Jean, ou un futur
développeur) puisse lire un fichier et comprendre non seulement **quoi
faire**, mais **pourquoi**, et reconnaître immédiatement un problème déjà
rencontré s'il se reproduit sur un futur VPS.

Ce n'est **pas** un tutoriel généraliste sur Ansible/Docker/Traefik — c'est
le récit précis de ce qui s'est réellement passé sur *notre* infrastructure,
avec *nos* erreurs et *nos* solutions.

## Comment lire un fichier de ce journal

Chaque fichier suit la même structure :
- **Objectif** — ce qu'on cherchait à accomplir dans cette phase
- **Prérequis** — ce qui devait déjà être en place avant de commencer
- **Chronologie détaillée** — les commandes exactes, dans l'ordre réel,
  y compris les tentatives qui ont échoué
- **Bugs rencontrés** — tableau récapitulatif : symptôme → cause réelle → correction
- **Validation finale** — comment on a confirmé que la phase était vraiment terminée
- **Fichiers produits** — ce qui a été ajouté au dépôt `vps-management-tool`

## État d'avancement de ce journal

- [x] Phase 1 — Bootstrap Ansible + première connexion SSH
- [x] Phase 2 — Comptes utilisateurs
- [x] Phase 3 — Durcissement SSH
- [x] Phase 4 — Firewall (ufw + fail2ban)
- [x] Phase 5 — Mises à jour automatiques + audit
- [x] Phase 6 — Docker
- [x] Phase 7 — Traefik + DNS + TLS
- [x] Phase 8 — GitHub (organisation, branches)
- [x] Phase 9a — CI/CD : mise en place jusqu'au premier déploiement dev
- [x] Phase 9b — CI/CD : premier déploiement en production
- [x] Phase 10 — Monitoring
- [x] Phase 11 — Sauvegardes
- [x] Phase 12 — Audit de sécurité
- [x] Phase 13 — Onboarding Jean

**Journal complet.** Prochaine étape : assembler ces 14 fichiers en un
seul document unique (`JOURNAL-COMPLET.md`), puis rédiger les runbooks
(`docs/runbooks/`) qui s'appuient dessus.