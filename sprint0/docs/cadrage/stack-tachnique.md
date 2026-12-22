# Stack technique — Plateforme de gestion de webinaires

La stack demandée pour le projet est la suivante. Les versions doivent être confirmées dans l'environnement de développement et les fichiers de dépendances au moment de l'installation.

## Technologies

- **PHP 8.5 et Laravel 13 — Backend :** règles métier, routage, validation et rendu des espaces utilisateur.
- **MySQL 8.0 — Base de données :** persistance relationnelle des comptes, profils, thèmes, sessions et inscriptions.
- **MVC Laravel — Organisation :** Models pour les données, Controllers pour l'orchestration HTTP, Services pour les cas métier, Form Requests pour la validation et Policies pour l'autorisation.
- **Tailwind CSS v4 et Preline UI — Interface :** styles responsives et composants d'interface.
- **JavaScript et Alpine.js — Interactions :** comportements interactifs côté navigateur.
- **Laravel Sanctum — Authentification API :** protection des endpoints API authentifiés. Les permissions par rôle doivent également être appliquées aux routes Web/API côté serveur.
- **PHPUnit — Tests :** tests unitaires et tests fonctionnels des règles métier, permissions et parcours critiques.
- **Git — Gestion des versions :** historique des changements et branches de travail.

## Architecture applicative proposée

```text
HTTP routes
	-> Form Requests (validation)
	-> Controllers
	-> Services (cas métier)
	-> Eloquent Models / MySQL
	-> Policies (autorisation des opérations)
```

L'interface peut utiliser les vues Laravel et Alpine.js; le mode de rendu et les limites entre routes Web et API sont à arrêter lors de la conception technique. Sanctum ne remplace pas les Policies, la vérification des rôles ni les contrôles de propriété des sessions.

## Points de vigilance

- Protéger l'inscription contre les doublons avec une contrainte unique en base et une validation côté service.
- Vérifier la capacité dans une transaction afin d'éviter le dépassement en cas de demandes simultanées.
- Vérifier le propriétaire intervenant de la session via une Policy, pas uniquement en masquant des boutons.
- Ne jamais inclure de secrets dans le dépôt; utiliser un fichier d'environnement local et un exemple sans secrets.
- Vérifier les exigences réelles de compatibilité entre versions de PHP, Laravel, Composer et les dépendances lors de l'installation.