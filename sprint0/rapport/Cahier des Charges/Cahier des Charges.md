# Cahier des Charges — Plateforme de gestion de webinaires

## Contexte et enjeux

La plateforme doit permettre de gérer le cycle de vie des webinaires depuis la découverte publique jusqu'au suivi administratif. Elle s'adresse aux visiteurs, participants, intervenants et administrateurs.

## Besoins fonctionnels

### Visiteur

- Consulter les sessions visibles publiquement.
- Rechercher et filtrer par thème.
- Consulter les détails d'une session.
- Créer un compte pour accéder aux fonctions participant.

### Participant

- Consulter les sessions et son profil.
- S'inscrire à une session disponible et annuler son inscription.
- Consulter ses inscriptions et rejoindre une session lorsqu'il y est autorisé.

### Intervenant

- Consulter uniquement ses sessions et leurs participants inscrits.
- Démarrer et clôturer ses propres sessions.
- Gérer son profil.

### Administrateur

- Gérer les thèmes, intervenants, sessions et participants.
- Suivre les inscriptions et consulter les statistiques.
- Administrer la plateforme et les utilisateurs selon les permissions validées.

## Entités

`User`, `Theme`, `Session`, `Inscription`, `Intervenant` et `Participant`. Les profils intervenant et participant sont associés à un utilisateur. Les cardinalités sont à confirmer dans le diagramme de données.

## Règles métier

1. Les autorisations sont contrôlées côté serveur.
2. Un participant ne peut pas s'inscrire deux fois à la même session.
3. Les inscriptions actives ne dépassent pas la capacité.
4. Un intervenant ne gère que ses propres sessions.
5. Une session terminée n'accepte plus d'inscriptions.

L'annulation doit libérer une place. La réinscription, le délai d'annulation, la fenêtre d'accès au lien et les transitions de statut restent à valider par le Product Owner.

## Contraintes techniques

PHP 8.5, Laravel 13, MySQL 8.0, Tailwind CSS v4, Preline UI, JavaScript, Alpine.js, Sanctum, PHPUnit et Git. La structure applicative sépare Models, Controllers, Services, Form Requests et Policies.

## Éléments à préciser

- Publication et visibilité des sessions.
- Informations obligatoires des profils.
- États et transitions des sessions et inscriptions.
- Contenu des statistiques et filtres.
- Notifications, rappels et règle d'accès au lien de réunion.
- Déploiement, sauvegardes et politique de conservation des données.

Ce cahier des charges est une synthèse de travail; la validation du Product Owner est nécessaire avant de traiter les points ouverts comme des règles définitives.