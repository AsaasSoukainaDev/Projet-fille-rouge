# Branche technique

Cette branche décrit les technologies demandées, l'architecture cible et l'état actuel du squelette. Les choix du prompt sont des exigences projet; la présence d'une dépendance n'implique pas que la fonctionnalité correspondante soit terminée.

## Stack demandée

- **PHP 8.5 et Laravel 13 :** backend MVC et rendu/application des règles métier.
- **MySQL 8.0 :** persistance relationnelle des utilisateurs, profils, thèmes, sessions et inscriptions.
- **Tailwind CSS v4 et Preline UI :** styles responsive et composants d'interface.
- **JavaScript et Alpine.js :** interactions dans les vues.
- **Laravel Sanctum :** authentification des endpoints API.
- **PHPUnit :** tests unitaires et fonctionnels.
- **Git :** historique des versions.

## État vérifié dans le dépôt

- `src/composer.json` déclare Laravel `^13.0`, Sanctum `^4.5`, PHP `^8.3` et PHPUnit dans les dépendances de développement.
- `src/package.json` déclare Tailwind CSS `^4.0` et Vite.
- Alpine.js et Preline ne figurent pas dans le `package.json` observé; leur intégration reste à réaliser.
- La connexion MySQL et les migrations métier ne sont pas encore configurées.
- La présence de Sanctum comme dépendance ne signifie pas que les routes et capacités d'authentification API sont configurées.

## Architecture cible

`Routes -> Form Requests -> Controllers -> Services -> Eloquent Models -> MySQL`, avec des Policies pour autoriser chaque opération. Les contrôleurs restent fins; les opérations d'inscription et de capacité sont isolées dans des Services et testées.

## Points techniques à traiter

- Configurer les routes API et Sanctum selon le mode d'authentification choisi.
- Installer et configurer Preline et Alpine avec Vite/Tailwind.
- Créer les migrations et clés étrangères.
- Ajouter une contrainte unique participant/session et traiter l'inscription en transaction pour prévenir les dépassements concurrents.
- Définir les Policies de rôle et de propriété des sessions.
- Ne pas versionner `.env`, identifiants ni secrets.
- Vérifier les versions réellement installées et le build dans l'environnement cible.
