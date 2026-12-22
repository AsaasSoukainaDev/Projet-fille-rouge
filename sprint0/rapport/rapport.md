---
layout: default
title: Rapport — Plateforme de gestion de webinaires
---

# Rapport du projet fil rouge

> **Version de travail — Sprint 0.** Ce rapport décrit le projet demandé et l'état vérifiable du dépôt. Les décisions qui attendent le Product Owner et les fonctionnalités non encore développées sont signalées comme telles.

## Table des matières

- [Remerciements](#remerciements)
- [Introduction](#introduction)
- [Contexte du projet](#contexte-du-projet)
- [Objectif de formation](#objectif-de-formation)
- [Cahier des charges](#cahier-des-charges)
- [Méthodologie de travail](#méthodologie-de-travail)
- [Planification](#planification)
- [Branche fonctionnelle](#branche-fonctionnelle)
- [Branche technique](#branche-technique)
- [Conception](#conception)
- [Réalisation](#réalisation)
- [Conclusion](#conclusion)

## Remerciements

Je tiens à exprimer ma profonde et sincère gratitude envers toutes les personnes qui ont contribué, de près ou de loin, à la réalisation de ce projet de plateforme de gestion de webinaires. Leur soutien, leur engagement et leurs encouragements ont été précieux tout au long de ce travail.

En premier lieu, j'adresse mes remerciements les plus chaleureux à M. ESSARRAJ Fouad, mon encadrant pédagogique, pour ses conseils avisés, sa disponibilité et ses retours constructifs. Son accompagnement et ses orientations méthodologiques m'ont aidée à mieux structurer ce projet et à faire progresser ma réflexion.

Je remercie également l'ensemble du corps professoral et administratif de Solicode pour la qualité de la formation dispensée. Les cours, les ateliers pratiques et les projets réalisés au cours de cette formation m'ont apporté les connaissances et les compétences mobilisées dans la conception de cette plateforme.

Ma reconnaissance va aussi à mes camarades de promotion pour les échanges, l'entraide et le partage de connaissances. Leur présence a contribué à enrichir mon apprentissage et à soutenir ma motivation tout au long de ce travail.

Enfin, j'adresse toute ma gratitude à ma famille pour son soutien et ses encouragements, qui m'ont aidée à poursuivre ce projet dans les meilleures conditions.

Merci à toutes et à tous.

## Introduction

Ce rapport présente l'analyse, la conception et la préparation progressive d'une plateforme Web de gestion de webinaires. Le projet concerne l'organisation de conférences, formations et événements en ligne, depuis leur découverte dans un catalogue public jusqu'à la gestion des sessions et des inscriptions.

Le document suit l'avancement du projet. Le dépôt contient le cadrage, les documents de conception, les 19 chapitres modulaires du rapport, une maquette HTML interactive fondée sur des données de démonstration et un squelette Laravel. Les fonctionnalités métier connectées à une base de données ne sont pas encore implémentées.

## Contexte du projet

La plateforme doit répondre aux besoins de quatre acteurs : le visiteur, le participant, l'intervenant et l'administrateur. Elle rassemble les informations sur les thèmes, les sessions, les profils et les inscriptions, tout en séparant les droits de chaque rôle.

Le lien de connexion à un webinaire est une information de session. Le prompt ne demande pas de construire un service de diffusion vidéo; l'intégration éventuelle avec un outil externe devra être définie séparément.

## Objectif de formation

Le projet permet de pratiquer progressivement le développement Web avec PHP et Laravel : structuration MVC, conception d'un modèle relationnel, validation des données, authentification, autorisation, tests automatisés, intégration frontend et gestion de versions. Les fonctionnalités sont découpées en incréments afin de garder une séparation claire entre les règles métier, les contrôleurs, les validations et les permissions.

## Cahier des charges

### 1. Contexte et enjeux

Les sessions, leurs intervenants, leur capacité et les inscriptions doivent être gérés dans un même système. Le produit doit offrir une consultation publique simple et des espaces sécurisés adaptés aux responsabilités de chaque utilisateur.

### 2. Besoins fonctionnels

- **Visiteur :** consulter, rechercher et filtrer les sessions par thème; voir leur détail; créer un compte.
- **Participant :** consulter les sessions, s'inscrire ou annuler une inscription, rejoindre une session et gérer son profil.
- **Intervenant :** consulter ses sessions et leurs participants, démarrer ou clôturer ses propres sessions et gérer son profil.
- **Administrateur :** gérer thèmes, intervenants, sessions, participants et inscriptions; consulter les statistiques; administrer la plateforme.

Les entités principales sont `User`, `Theme`, `Session`, `Inscription`, `Intervenant` et `Participant`. Le détail des attributs et cardinalités reste à confirmer dans le modèle de données.

### 3. Règles métier

- Chaque rôle accède uniquement aux actions autorisées; le contrôle est réalisé côté serveur.
- Un participant ne peut pas avoir deux inscriptions actives à la même session.
- Les inscriptions actives ne dépassent jamais la capacité maximale.
- Un intervenant ne peut gérer que ses propres sessions.
- Une session terminée n'accepte plus d'inscription.
- L'annulation libère une place; le délai d'annulation et les modalités de réinscription restent à valider.

### 4. Contraintes et points à confirmer

La stack demandée est PHP 8.5, Laravel 13, MySQL 8.0, Tailwind CSS v4, Preline UI, JavaScript, Alpine.js, Laravel Sanctum et PHPUnit. Les règles de publication des sessions, les états complets et transitions possibles, l'accès au lien de réunion, les données de profil et les indicateurs statistiques sont à préciser avec le Product Owner.

La capacité doit rester cohérente en cas de demandes d'inscription simultanées; la conception devra donc s'appuyer sur des contraintes de base de données et une transaction. Les secrets ne doivent jamais être versionnés.

Le cahier des charges détaillé est dans [Cahier des Charges](Cahier%20des%20Charges/Cahier%20des%20Charges.md) et la [note de cadrage](../docs/cadrage/note-cadrage.md).

## Méthodologie de travail

### Méthodologie Scrum

Le travail est organisé par sprints, avec un objectif convenu, un backlog priorisé, une revue et une rétrospective. Le backlog emploie les User Stories, les critères d'acceptation, MoSCoW, INVEST et des Story Points de Fibonacci. Les dates, priorités et estimations restent à valider avec le Product Owner.

![Schéma du cycle Scrum : rôles, Product Backlog, Sprint Planning, Sprint Backlog, Daily Stand Up, revue, rétrospective et incrément terminé](assets/scrum.png)

*Figure — Cycle de travail Scrum.*

Le [Product Backlog](../scrum/product-backlog.md) contient 26 User Stories proposées : 21 Must Have (92 points), 3 Should Have (8 points) et 2 Could Have (8 points), soit 108 Story Points indicatifs. Ces estimations et leur priorité restent à confirmer par le Product Owner. Le [Sprint 0](../sprints/sprint-0.md) couvre le cadrage et la préparation; sa revue n'est pas déclarée comme réalisée. Voir aussi la [méthode Scrum](SCRUM/methode_scrum.md).

### Processus 2TUP

La démarche 2TUP est utilisée comme repère pour faire avancer en parallèle :

- la **branche fonctionnelle**, qui précise les profils, les parcours, les règles métier et les critères d'acceptation;
- la **branche technique**, qui précise le modèle, l'architecture Laravel, les autorisations, les dépendances et la stratégie de tests.

Les deux branches convergent à chaque incrément vers une fonctionnalité conçue, développée et vérifiée. Le schéma adapté est dans [2TUP](2TUP/methode-2tup.md).

### Design Thinking

La démarche centrée utilisateur suit les étapes empathie, définition, idéation, prototype et test. Les personas actuels sont des hypothèses basées sur le prompt; ils ne sont pas présentés comme des résultats d'entretiens. Les étapes de recherche et de test utilisateur restent à réaliser. Voir [Design Thinking](design_thinking/design_thinking.md).

![Les cinq étapes du Design Thinking : empathie, définition, idéation, prototype et test](assets/design_thinking.png)

*Figure — Les cinq étapes du Design Thinking.*

## Planification

| Incrément | Objectif proposé | État |
|---|---|---|
| Sprint 0 | Cadrer les rôles et règles, préparer le backlog, la conception, le rapport et le squelette technique. | Documents préparés; revue et validation du Product Owner à effectuer. |
| Sprint suivant | À planifier avec le Product Owner à partir des dépendances et priorités du backlog. | Non planifié. |

Aucune date ni durée n'est fixée dans ce rapport. Le détail du Sprint 0 est maintenu dans `sprints/sprint-0.md`.

## Branche fonctionnelle

### Carte d'empathie et personas

Les quatre profils sont détaillés dans [la carte d'empathie](../docs/analyse/empathie.md) et les [fiches Personas](../docs/analyse/personas.md) : Nour (visiteur), Oumaima (participante), Yassir (intervenant) et Karim (administrateur). Ils décrivent les objectifs, attentes et points de friction associés à chaque rôle; leurs parcours restent à valider avec des utilisateurs représentatifs.

### Définition du problème

**Comment pourrions-nous aider les visiteurs à trouver des webinaires pertinents et permettre aux participants, intervenants et administrateurs de gérer leurs actions sans compromettre la capacité des sessions ni la confidentialité des données ?**

### Idéation

Les pistes initiales sont un catalogue filtrable par thème, des détails de session complets, des dashboards par rôle, une inscription avec contrôle transactionnel de capacité et des outils d'administration. Elles sont décrites dans le backlog et doivent être priorisées avec le Product Owner.

### Diagramme de cas d'utilisation

```mermaid
flowchart LR
    V[Visiteur] --> C[Consulter et filtrer le catalogue]
    V --> A[Créer un compte]
    P[Participant] --> C
    P --> I[S'inscrire ou annuler]
    P --> J[Rejoindre une session]
    P --> PR[Gérer son profil]
    S[Intervenant] --> MS[Consulter ses sessions]
    S --> L[Consulter les inscrits]
    S --> ST[Démarrer ou clôturer ses sessions]
    S --> PR
    AD[Administrateur] --> G[Gérer thèmes, sessions et profils]
    AD --> GI[Suivre les inscriptions]
    AD --> D[Consulter les statistiques]
```

## Branche technique

### Stack technologique

| Technologie | Rôle | État vérifié dans le dépôt |
|---|---|---|
| PHP 8.5 | Runtime backend | Environnement disponible; `composer.json` autorise PHP `^8.3`. |
| Laravel 13 | Framework MVC | Dépendance `^13.0` dans `src/composer.json`; squelette généré. |
| MySQL 8.0 | Base relationnelle | Cible du projet; serveur et connexion restent à configurer/vérifier. |
| Tailwind CSS v4 | Styles | Dépendance `^4.0` dans `src/package.json`; build à vérifier. |
| Preline UI | Composants d'interface | Demandé; intégration non vérifiée à ce stade. |
| Alpine.js | Interactions frontend | Demandé; dépendance non présente dans le `package.json` observé. |
| Laravel Sanctum | Authentification API | Dépendance `^4.5` installée; configuration API à compléter. |
| PHPUnit | Tests | Dépendance configurée; les deux tests d'exemple du squelette passent, mais les tests métier restent à écrire. |

La stack demandée est décrite plus en détail dans [la branche technique](Branch_Technique/branch_technique.md).

### Architecture logicielle

L'architecture cible sépare Models, Controllers, Services, Form Requests et Policies. Les Services portent les cas métier comme inscription, annulation et transition de statut; les Policies vérifient le rôle et la propriété de la ressource. Voir [l'architecture du système](architecture_du_system/architecture-du-systeme.md) et la [matrice des permissions](../docs/architecture/matrice-permissions.md).

### Prototype : fonctionnalités et classes

À ce stade, le dépôt contient le squelette Laravel et les composants standard `User`, `Controller` et `AppServiceProvider`. Les modèles, migrations, contrôleurs et tests spécifiques aux thèmes, sessions, profils et inscriptions restent à créer. Le diagramme métier est une proposition, pas une description de classes déjà implémentées.

## Conception

### Diagramme de classes initial

```mermaid
classDiagram
    class User {
      +id
      +name
      +email
      +role
    }
    class ParticipantProfile {
      +user_id
    }
    class SpeakerProfile {
      +user_id
    }
    class Theme {
      +id
      +name
      +description
    }
    class WebinarSession {
      +id
      +theme_id
      +speaker_id
      +title
      +starts_at
      +duration
      +capacity
      +status
    }
    class Registration {
      +id
      +participant_id
      +session_id
      +status
    }
    User "1" --> "0..1" ParticipantProfile
    User "1" --> "0..1" SpeakerProfile
    Theme "1" --> "0..*" WebinarSession
    SpeakerProfile "1" --> "0..*" WebinarSession
    ParticipantProfile "1" --> "0..*" Registration
    WebinarSession "1" --> "0..*" Registration
```

Le nom `WebinarSession` est une convention de code proposée pour distinguer l'entité métier Session des sessions HTTP de Laravel. Les champs et cardinalités sont à confirmer avant migration.

### Maquettes

La [maquette HTML interactive](../docs/conception/maquettes/index.html) présente le catalogue, les filtres, les détails et des espaces de démonstration. Elle utilise des données fictives et ne communique pas avec le backend; elle ne constitue donc pas une fonctionnalité livrée. Les principes d'interface et d'accessibilité figurent dans le [UI Kit](../docs/conception/ui-kit.md); la validation des maquettes et les tests responsive restent à effectuer.

## Réalisation

### État du code

Le dossier `src/` contient un squelette Laravel 13, la dépendance Sanctum et Tailwind CSS v4. Les fichiers Laravel standard (modèle `User`, contrôleur de base, routes et migrations d'exemple) sont présents, mais aucun modèle, route, migration, service, Policy, interface ou test métier propre aux webinaires n'a encore été implémenté. La connexion MySQL reste à configurer; Alpine.js et Preline ne figurent pas dans les dépendances frontend observées.

Les deux tests d'exemple Laravel passent (2 tests, 2 assertions); ils ne vérifient pas les règles métier. Les fonctionnalités décrites dans le cahier des charges sont donc **planifiées, non réalisées**. Les prochaines étapes sont la validation du modèle de données et des rôles, la configuration MySQL/API, puis un premier parcours vertical avec authentification, Policy et tests métier.

### Interfaces

Aucune interface métier n'est encore intégrée. Les maquettes décrivent l'expérience attendue; elles ne doivent pas être confondues avec des pages fonctionnelles.

## Conclusion

Le projet dispose maintenant d'un cadrage, d'une analyse des quatre profils, d'un backlog priorisé de 26 User Stories, de chapitres de rapport complétés, d'une maquette de démonstration et d'un squelette Laravel. La sécurité par rôle et le respect de la capacité sont des exigences centrales de la future implémentation. Le produit métier reste à développer et à tester; le rapport devra être actualisé après validation du Product Owner et livraison des premiers parcours fonctionnels.
