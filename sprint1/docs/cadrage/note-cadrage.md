# Note de cadrage — Plateforme de gestion de webinaires

## 1. Contexte et objectif

La plateforme organise des conférences, formations et événements en ligne depuis un espace public et des espaces adaptés à chaque rôle. Elle centralise les thèmes, sessions, intervenants, participants et inscriptions; elle ne remplace pas l'outil de visioconférence associé au lien de la session.

L'objectif est de fournir une expérience complète depuis la découverte d'une session jusqu'à sa clôture, avec contrôle d'accès côté serveur et capacité d'inscription respectée.

## 2. Acteurs

- **Visiteur :** consulte les sessions, recherche et filtre par thème, consulte le détail et peut créer un compte.
- **Participant :** consulte les sessions, s'inscrit ou annule son inscription, rejoint une session et gère son profil.
- **Intervenant :** consulte ses sessions et leurs participants, démarre et clôture ses sessions, et gère son profil.
- **Administrateur :** gère les thèmes, intervenants, sessions et participants, suit les inscriptions, consulte les statistiques et administre la plateforme.

## 3. Objectifs

1. Permettre aux visiteurs de découvrir les sessions et de créer un compte.
2. Permettre aux administrateurs de gérer les données de référence, les sessions, les comptes et les inscriptions.
3. Permettre aux participants de gérer leurs inscriptions et aux intervenants de gérer leurs propres sessions.
4. Appliquer les permissions par rôle à chaque route et opération protégée.
5. Vérifier les règles d'inscription, la capacité disponible et les changements de statut par des tests automatisés.

Les dates de livraison et les seuils de réussite seront fixés avec le Product Owner lors de la planification des sprints.

## 4. Périmètre fonctionnel

### Espace public

- Consulter les sessions publiées et à venir.
- Rechercher et filtrer les sessions par thème.
- Consulter les détails, l'intervenant, la date, la durée, les places disponibles et le statut.
- Créer un compte participant.

### Espace participant

- Gérer son profil.
- S'inscrire à une session ou annuler son inscription.
- Consulter ses inscriptions.
- Rejoindre la session à l'aide de son lien lorsque la session est accessible.

### Espace intervenant

- Gérer son profil.
- Consulter ses sessions et la liste des participants inscrits.
- Démarrer et clôturer uniquement ses propres sessions.

### Espace administrateur

- Gérer les thèmes, intervenants, sessions et participants.
- Suivre les inscriptions.
- Consulter les statistiques de la plateforme.
- Administrer les utilisateurs et leurs rôles.

## 5. Entités métier

- **User :** compte, informations d'authentification et rôle.
- **Theme :** catégorie d'une session.
- **Session :** webinaire programmé, rattaché à un thème et à un intervenant.
- **Inscription :** association entre un participant et une session.
- **Intervenant et Participant :** profils métier liés à un utilisateur.

Les cardinalités et attributs détaillés sont à confirmer dans le modèle de données.

## 6. Règles métier

- Chaque rôle n'accède qu'aux fonctionnalités qui lui sont autorisées; les contrôles sont appliqués côté serveur.
- Un participant ne peut avoir qu'une inscription active à une même session.
- Le nombre d'inscriptions actives ne peut dépasser la capacité maximale de la session.
- Un intervenant ne consulte et ne modifie que ses propres sessions, sauf action administrative autorisée.
- Une session terminée n'accepte plus d'inscriptions.
- Une inscription annulée ne compte plus dans les places occupées.
- Les opérations concurrentes d'inscription doivent préserver la limite de capacité.

Les états complets d'une session, les règles de publication et la possibilité de réinscription après annulation seront précisés avec le Product Owner.

## 7. Choix techniques

Le projet utilise PHP 8.5, Laravel 13, MySQL 8.0, Tailwind CSS v4, Preline UI, JavaScript, Alpine.js, Laravel Sanctum pour l'authentification API et PHPUnit. L'application suit MVC avec séparation entre Models, Controllers, Services, Form Requests et Policies.

## 8. Hors périmètre à confirmer

Le prompt ne demande pas de développer la visioconférence elle-même, le paiement ni une application mobile native. La plateforme fournit un lien de réunion; toute intégration externe ou fonction supplémentaire devra être validée avant d'être ajoutée au backlog.

## 9. Validation

Cette note et les priorités du MVP sont à valider par le formateur dans son rôle de Product Owner.

**Statut :** proposition initiale à valider.