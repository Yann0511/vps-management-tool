# vps-management-tool

Outil interne de configuration, sécurisation, déploiement et maintenance
des VPS de l'entreprise. Conçu pour être réutilisable d'un serveur à l'autre
et d'un projet à l'autre.

## Statut

🚧 Phase 1 en cours — bootstrap Ansible et accès de secours.
Voir `docs/CHANGELOG.md` pour le détail des phases complétées.

## Prérequis sur le poste de contrôle

- WSL2 (Debian) si vous êtes sous Windows — Ansible ne tourne pas nativement sur Windows.
- Ansible installé (`sudo apt install ansible`).
- Une clé SSH dédiée à l'administration VPS, protégée par passphrase.

## Structure du dépôt

```
vps-management-tool/
├── ansible.cfg          # configuration Ansible du projet
├── inventory/           # serveurs gérés (hosts.ini) + variables par hôte
├── playbooks/           # un playbook par grande étape (sécurité, docker, etc.)
├── roles/               # rôles Ansible réutilisables, un par responsabilité
├── projects/            # config déclarative par projet applicatif (domaine, repo, DB...)
├── scripts/             # petits utilitaires Bash (health-check, restauration manuelle)
└── docs/                # documentation, changelog
```

## Utilisation (à ce stade)

```bash
# Renseigner l'IP réelle du VPS dans inventory/hosts.ini, puis :
ansible all -m ping
```

Rien d'autre n'est encore automatisé — les playbooks arrivent phase par phase.

## Principe

Chaque automatisation ajoutée à cet outil doit être :
- idempotente (relancer un playbook ne doit rien casser) ;
- documentée (objectif, prérequis, ce qu'elle modifie, comment revenir en arrière) ;
- indépendante du projet applicatif spécifique (config externalisée dans `projects/`).
