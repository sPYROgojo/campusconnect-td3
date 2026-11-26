# Notes de Sprint — CAM Sprint 1 — Accès sécurisé

## Sprint Goal

« Permettre à une étudiante de créer son compte et de se connecter de façon sécurisée, de découvrir les événements publiés par les organisateurs et de s'y inscrire, sans exposer de données personnelles. »

- Dates : du 26/11/2026 au 10/12/2026 (2 semaines)
- Volume engagé : 6 User Stories, 20 Story Points

## Tickets Jira concernés

| Clé | User Story | SP | Responsable |
|---|---|---|---|
| CAM-55 | Créer un compte (mot de passe haché, politique de mot de passe, pas d'énumération de comptes) | 3 | Dachi |
| CAM-56 | Se connecter (protection contre la force brute, expiration de session, HTTPS) | 2 | Miguel |
| CAM-58 | Créer un événement (contrôle d'accès organisateur, protection XSS et injection SQL) | 5 | Maxime |
| CAM-54 | Consulter la liste des événements (aucune donnée personnelle exposée, contenus échappés) | 3 | Tibo |
| CAM-57 | S'inscrire à un événement (identité issue de la session, contrôles côté serveur, protection CSRF) | 5 | Miguel |
| CAM-62 | Annuler son inscription (uniquement ses propres inscriptions, protection CSRF) | 2 | Dachi |

## Compte rendu du Sprint Planning

- **Pourquoi :** l'authentification, la publication et l'inscription sont les fonctions les plus exposées aux attaques. Elles sont traitées dès le premier Sprint, avec des critères de sécurité dans chaque story.
- **Quoi :** les 5 stories Must et une Should (CAM-62), soit 20 SP. Le Sprint couvre tout le parcours : publier, découvrir, s'inscrire, annuler.
- **Comment :** 11 sous-tâches de sécurité (CAM-69 à CAM-79), réparties entre les 4 membres du groupe. Règle WIP : une sous-tâche « In Progress » par personne, trois au maximum pour l'équipe.
- **Risques identifiés :** volume ambitieux pour un premier Sprint (CAM-62 retourne au Product Backlog en premier si besoin) ; dépendance CAM-58 → CAM-54 → CAM-57 (champs d'un événement et données publiques), traitée au Daily Scrum n°2.

## Remarque

Ce dépôt sert uniquement à la traçabilité Jira–GitHub. Aucune application n'est développée et aucun pipeline n'est configuré. Mentionner la clé CAM-55 dans la branche, le commit et la Pull Request ne change pas automatiquement le statut du ticket Jira.
