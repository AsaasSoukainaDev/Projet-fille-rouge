# Architecture du système

## Architecture MVC et responsabilités

```mermaid
flowchart LR
    Browser[Navigateur : Blade, Tailwind, Alpine] --> Routes[Routes Web / API]
    Routes --> Middleware[Authentification et middleware]
    Middleware --> Request[Form Requests]
    Request --> Controller[Controllers]
    Controller --> Policy[Policies]
    Policy --> Service[Services métier]
    Service --> Model[Eloquent Models]
    Model --> DB[(MySQL 8)]
    Controller --> View[Réponse ou vue]
    View --> Browser
```

- **Models :** entités, relations et persistance Eloquent.
- **Controllers :** orchestration des requêtes HTTP.
- **Form Requests :** validation des entrées.
- **Services :** cas d'usage et invariants métier.
- **Policies :** contrôle d'accès selon rôle et propriété.
- **Vues :** écrans publics et tableaux de bord par rôle.

## Modèle métier initial

```mermaid
erDiagram
    USER ||--o| PARTICIPANT_PROFILE : has
    USER ||--o| SPEAKER_PROFILE : has
    THEME ||--o{ WEBINAR_SESSION : classifies
    SPEAKER_PROFILE ||--o{ WEBINAR_SESSION : presents
    WEBINAR_SESSION ||--o{ REGISTRATION : has
    PARTICIPANT_PROFILE ||--o{ REGISTRATION : books
```

`WEBINAR_SESSION` désigne l'entité métier Session; le nom technique évite la collision avec les sessions HTTP Laravel. Le choix de rôle (colonne `role` ou tables dédiées), les attributs et les cardinalités doivent être validés avant les migrations.

## Sécurité

Toutes les routes privées nécessitent une authentification. Les Policies vérifient notamment qu'un participant n'accède qu'à son profil et ses inscriptions et qu'un intervenant n'agit que sur ses sessions. Les contrôles sont exécutés côté serveur; cacher une action dans l'interface ne constitue pas une protection.

## Cohérence des inscriptions

Une contrainte unique empêche les doublons actifs selon le modèle retenu. Le contrôle de capacité et la création d'inscription sont protégés par transaction afin que plusieurs demandes simultanées ne dépassent pas le nombre de places. Une session terminée refuse toute nouvelle inscription. L'annulation met à jour l'état et libère la place selon la règle confirmée.

## État d'implémentation

Ce document présente l'architecture cible. Le dépôt contient actuellement le squelette Laravel, mais pas les modèles métier, migrations, services, policies ou routes décrits ici.