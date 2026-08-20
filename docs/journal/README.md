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
- [ ] Phase 2 — Comptes utilisateurs
- [ ] Phase 3 — Durcissement SSH
- [ ] Phase 4 — Firewall (ufw + fail2ban)
- [ ] Phase 5 — Mises à jour automatiques + audit
- [ ] Phase 6 — Docker
- [ ] Phase 7 — Traefik + DNS + TLS
- [ ] Phase 8 — GitHub (organisation, branches)
- [ ] Phase 9 — CI/CD (dev + prod)
- [ ] Phase 10 — Monitoring
- [ ] Phase 11 — Sauvegardes
- [ ] Phase 12 — Audit de sécurité
- [ ] Phase 13 — Onboarding Jean

Chaque case sera cochée au fur et à mesure que le fichier correspondant est
rédigé et validé.
