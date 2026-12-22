# Vision produit — Plateforme de gestion de webinaires

## Vision

Offrir un point de rencontre fiable entre organisateurs, intervenants et participants : découvrir des webinaires, gérer les sessions et les inscriptions, puis rejoindre l'événement au bon moment.

## Problème à résoudre

La planification, la promotion, la gestion des places et le suivi des intervenants demandent une information cohérente et des responsabilités claires. La plateforme rassemble ces opérations dans une application Web à quatre espaces et limite chaque action selon le rôle de l'utilisateur.

## Utilisateurs

- Les visiteurs découvrent les sessions sans compte.
- Les participants créent un compte, réservent une place et gèrent leurs inscriptions.
- Les intervenants gèrent leurs propres sessions et consultent leurs inscrits.
- Les administrateurs pilotent les données, les inscriptions et les statistiques de la plateforme.

## Valeur attendue

- Pour les participants : découvrir facilement une session et savoir si une place est disponible.
- Pour les intervenants : accéder aux informations utiles à l'animation de leurs sessions.
- Pour les administrateurs : gérer les contenus et suivre l'activité depuis un tableau de bord.
- Pour la plateforme : préserver la capacité et protéger les données par des autorisations serveur.

## Objectifs du produit

- Publier des sessions consultables, recherchables et filtrables par thème.
- Gérer thèmes, sessions, profils, intervenants et participants.
- Permettre l'inscription et l'annulation dans le respect des règles métier.
- Proposer des espaces dédiés aux quatre rôles.
- Fournir des statistiques utiles à l'administration.

## Principes de réussite

- Les rôles ne peuvent effectuer que les actions qui leur sont accordées.
- Un participant ne peut pas s'inscrire deux fois à la même session.
- Le nombre d'inscriptions actives reste inférieur ou égal à la capacité de la session.
- Une session terminée n'accepte plus d'inscription.
- Les parcours critiques sont vérifiés par des tests PHPUnit.

Les indicateurs chiffrés, le contenu exact des statistiques et les règles de publication restent à définir avec le Product Owner.

## Limites à ce stade

La plateforme gère le lien de connexion, mais le prompt ne demande pas de construire un service de visioconférence. Paiement, application mobile, rappels automatisés et intégrations externes restent à décider avant de les inclure au backlog.