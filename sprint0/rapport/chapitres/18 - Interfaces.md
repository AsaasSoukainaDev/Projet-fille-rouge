# Interfaces

À ce stade, aucune interface métier des webinaires n'est intégrée dans `src/`. Le squelette Laravel contient encore l'écran d'accueil standard; les vues ci-dessous sont des besoins de conception et non des écrans livrés.

## Interfaces prévues

- **Site public :** catalogue, recherche, filtre par thème et détail d'une session.
- **Espace participant :** profil, inscriptions à venir, historique, annulation et accès autorisé au lien.
- **Espace intervenant :** sessions qui lui appartiennent, listes d'inscrits et commandes de démarrage/clôture.
- **Espace administrateur :** indicateurs et gestion des thèmes, sessions, intervenants, participants et inscriptions.

Les vues devront traiter les états de chargement, erreur, liste vide, session complète ou terminée, succès, validation et accès refusé. Sur mobile, la navigation et les tableaux doivent rester utilisables. Les maquettes textuelles sont dans `docs/conception/maquettes/maquettes-initiales.md`; leur intégration et leur validation restent à faire.
