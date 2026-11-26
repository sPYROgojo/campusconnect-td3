# Notes de Sprint — CAM Sprint 1 — Accès sécurisé

## Sprint Goal

« Permettre à une étudiante de créer son compte et de se connecter de façon sécurisée, puis de découvrir les événements publiés par les organisateurs, sans exposer de données personnelles. »

- Dates : du 26/11/2026 au 10/12/2026 (2 semaines)
- Volume engagé : 4 User Stories, 13 Story Points

## Tickets Jira concernés

| Clé | User Story | SP | Responsable |
|---|---|---|---|
| CAM-55 | Créer un compte (mot de passe haché, politique de mot de passe, pas d'énumération de comptes) | 3 | Dachi |
| CAM-56 | Se connecter (protection contre la force brute, expiration de session, HTTPS) | 2 | Miguel |
| CAM-58 | Créer un événement (contrôle d'accès organisateur, protection XSS et injection SQL) | 5 | Maxime |
| CAM-54 | Consulter la liste des événements (aucune donnée personnelle exposée, contenus échappés) | 3 | Tibo |

## Compte rendu du Sprint Planning

- **Pourquoi :** l'authentification et la publication d'événements sont les fonctions les plus exposées aux attaques. Elles sont traitées dès le premier Sprint, avec des critères de sécurité dans chaque story.
- **Quoi :** 4 stories Must (13 SP). CAM-57 (S'inscrire, 5 SP) reste dans le Product Backlog : elle dépend du compte, de la connexion et de la liste.
- **Comment :** 9 sous-tâches de sécurité (CAM-69 à CAM-77), réparties entre les 4 membres du groupe. Règle WIP : une sous-tâche « In Progress » par personne, trois au maximum pour l'équipe.
- **Risque identifié :** dépendance CAM-58 → CAM-54 (champs d'un événement et données publiques), traitée au Daily Scrum n°2.

## Remarque

Ce dépôt sert uniquement à la traçabilité Jira–GitHub. Aucune application n'est développée et aucun pipeline n'est configuré. Mentionner la clé CAM-55 dans la branche, le commit et la Pull Request ne change pas automatiquement le statut du ticket Jira.
