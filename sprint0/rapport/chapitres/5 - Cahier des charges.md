# Cahier des charges

## Objectif

Développer une plateforme Web sécurisée pour découvrir, planifier et gérer des webinaires, leurs intervenants, les participants et les inscriptions.

## Acteurs et besoins

- **Visiteur :** consulter les sessions publiques, rechercher et filtrer par thème, voir les détails et créer un compte.
- **Participant :** consulter les sessions, s'inscrire ou annuler, rejoindre une session autorisée et gérer son profil.
- **Intervenant :** consulter ses sessions et leurs inscrits, démarrer ou clôturer ses propres sessions et gérer son profil.
- **Administrateur :** gérer thèmes, intervenants, sessions, participants et inscriptions; consulter les statistiques et administrer la plateforme.

## Entités principales

`User`, `Theme`, `Session`, `Inscription`, `Intervenant` et `Participant`. Les profils intervenant et participant sont associés à des comptes utilisateur. Les attributs et cardinalités sont à confirmer pendant la conception du modèle relationnel.

## Règles métier

1. Chaque utilisateur accède uniquement aux actions autorisées par son rôle; le contrôle est côté serveur.
2. Un participant ne peut pas avoir plus d'une inscription active à la même session.
3. Les inscriptions actives ne dépassent pas la capacité maximale, y compris en cas de demandes simultanées.
4. Un intervenant ne consulte et ne gère que ses propres sessions, sauf privilège administratif explicitement défini.
5. Une session terminée n'accepte plus d'inscription.
6. Une annulation libère une place; le délai d'annulation et les modalités de réinscription restent à valider.

## Contraintes techniques

PHP 8.5, Laravel 13, MySQL 8.0, Tailwind CSS v4, Preline UI, JavaScript, Alpine.js, Laravel Sanctum et PHPUnit. L'architecture applicative sépare Models, Controllers, Services, Form Requests et Policies.

## Décisions à confirmer

La publication des sessions, les champs de profil, les transitions de statut, l'accès temporel au lien, les statistiques, les notifications et la politique d'annulation doivent être précisés avec le Product Owner. La diffusion vidéo elle-même et les paiements ne sont pas décrits dans le périmètre fourni.
