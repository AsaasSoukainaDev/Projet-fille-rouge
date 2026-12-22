# Plateforme de gestion de webinaires

La Plateforme de gestion de webinaires est une application Web pour organiser des conférences, formations et événements en ligne. Elle propose un espace public ainsi que des espaces sécurisés pour l'administration, les intervenants et les participants.

## Objectif

Centraliser la gestion des thèmes, sessions, intervenants, utilisateurs et inscriptions, tout en appliquant des permissions adaptées aux rôles et en respectant la capacité de chaque session.

## Acteurs

- **Visiteur :** consulte, recherche et filtre les sessions, puis crée un compte.
- **Participant :** s'inscrit ou annule son inscription, rejoint une session et gère son profil.
- **Intervenant :** consulte ses sessions et leurs participants, démarre ou clôture une session et gère son profil.
- **Administrateur :** gère les thèmes, intervenants, sessions, participants, inscriptions et statistiques.

## Technologies

- PHP 8.5 et Laravel 13
- MySQL 8.0
- Tailwind CSS v4 et Preline UI
- JavaScript et Alpine.js
- Laravel Sanctum pour l'authentification API
- PHPUnit pour les tests
- Git pour la gestion des versions

## Architecture

L'application suit MVC avec une séparation des responsabilités entre Models, Controllers, Services, Form Requests et Policies. Les règles d'accès doivent être vérifiées côté serveur; l'interface ne constitue pas un contrôle de sécurité.

## Règles clés

- Un participant ne peut s'inscrire qu'une fois à une session.
- Le nombre d'inscriptions ne dépasse pas la capacité disponible.
- Un intervenant ne gère que ses propres sessions.
- Une session terminée n'accepte plus d'inscriptions.

## Organisation du dépôt

- `docs/cadrage/` : contexte, périmètre et choix techniques.
- `docs/analyse/` : besoins, empathie et profils utilisateurs.
- `docs/produit/` : vision et objectifs du produit.
- `docs/conception/` : parcours et maquettes d'interface.
- `docs/architecture/` : MVC, modèle de données et décisions techniques.
- `scrum/` : règles et Product Backlog.
- `sprints/` : planification, revues et rétrospectives.
- `rapport/` : rapport du projet et annexes méthodologiques.
- `tutoriels/` : travaux pratiques et ateliers.
- `src/` : code source de l’application.

Le [rapport du projet](rapport/rapport.md) suit l'analyse, l'architecture et l'avancement des fonctionnalités.

## Méthode de travail

Le travail est organisé progressivement par sprints Scrum. Les besoins sont décrits sous forme de User Stories, priorisés avec MoSCoW, vérifiés selon INVEST et estimés en Story Points de Fibonacci. Les priorités et estimations restent à valider par le Product Owner.

## Équipe

- L’apprenant : analyse, conception et réalisation.
- Le formateur : Product Owner, validation du périmètre et des priorités.

## État du projet

Le dépôt contient les documents de cadrage, le rapport de travail et un squelette Laravel 13 avec Sanctum et Tailwind CSS v4. Les fonctionnalités métier restent à développer progressivement à partir du backlog; la configuration MySQL, Alpine.js et Preline doit encore être vérifiée ou complétée.
