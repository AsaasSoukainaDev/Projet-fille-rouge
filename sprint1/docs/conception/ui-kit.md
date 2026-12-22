# Principes d'interface — UI Kit initial

## Direction générale

L'interface doit être professionnelle, sobre et adaptée à un outil de gestion récurrent. Le catalogue public met en avant la prochaine programmation; les dashboards privilégient la lecture rapide et l'accès aux actions fréquentes.

## Principes communs

- Navigation distincte pour le site public et les espaces authentifiés.
- Chaque dashboard possède un titre de page clair, un header avec le profil courant et une navigation adaptée au rôle.
- Sur grand écran, utiliser une sidebar persistante; sur mobile, la remplacer par une navigation compacte accessible.
- Les tableaux doivent proposer états vides, chargement, erreur, pagination ou stratégie de liste longue à confirmer.
- Les formulaires indiquent les champs requis, les erreurs au niveau du champ et un résumé de validation si utile.
- Les statuts utilisent à la fois un libellé et une indication visuelle, jamais la couleur seule.
- Les actions destructives demandent confirmation; les retours utilisent des notifications accessibles.

## Composants à concevoir

- Barre de navigation publique et navigation latérale par rôle.
- Cartes de session avec thème, date, intervenant, capacité et statut.
- Filtres de catalogue par thème, date et statut si validés.
- Tableau de gestion avec recherche, filtres et actions par ligne.
- Formulaire de session avec sélection du thème et de l'intervenant.
- Indicateur de capacité et état d'inscription.
- Cartes statistiques réservées à l'espace administrateur.
- Dialogues de confirmation et notifications de succès/erreur.

## Accessibilité et responsive

- Parcours réalisables au clavier avec focus visible.
- Libellés associés aux champs et boutons nommés clairement.
- Contrastes et tailles de zones tactiles à vérifier lors des maquettes.
- Pas d'information communiquée uniquement par la couleur.
- Vérifier les vues publiques et dashboards sur mobile et desktop.

## À produire

Les wireframes et les décisions de palette, typographie, icônes et densité seront définis dans les maquettes, puis revus par le Product Owner avant l'intégration Tailwind/Preline.