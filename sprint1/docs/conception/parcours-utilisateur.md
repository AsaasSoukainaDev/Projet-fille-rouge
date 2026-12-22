# Parcours utilisateur — Plateforme de gestion de webinaires

## Visiteur : découvrir une session

1. Le visiteur ouvre le catalogue public.
2. Il recherche une session ou filtre la liste par thème.
3. Il ouvre le détail pour consulter la date, la durée, l'intervenant, le statut et les places disponibles.
4. Il choisit de s'inscrire et est invité à créer un compte ou à se connecter.

## Participant : s'inscrire

1. Le participant connecté ouvre le détail d'une session à venir.
2. Le système affiche la disponibilité et l'état de son inscription.
3. Il demande une inscription.
4. Le serveur vérifie le rôle, l'absence d'inscription active, l'état de la session et la capacité dans une opération atomique.
5. Si les conditions sont réunies, l'inscription est confirmée; sinon, une explication est affichée.

Le participant peut annuler une inscription active. La place est alors libérée selon la règle de réinscription à confirmer.

## Intervenant : clôturer une session

1. L'intervenant connecté ouvre son espace et consulte ses sessions.
2. Il sélectionne une session qui lui appartient.
3. Il démarre ou clôture la session.
4. Le serveur vérifie la propriété de la session et la transition de statut autorisée.
5. Le nouveau statut est affiché; une session terminée ne permet plus de nouvelles inscriptions.

## Administrateur : gérer la plateforme

L'administrateur ouvre son tableau de bord, consulte les indicateurs, puis accède aux listes de thèmes, sessions, intervenants, participants et inscriptions pour gérer les données et le suivi.

## Écrans à concevoir

- Catalogue public, recherche et filtres.
- Détail d'une session et inscription/annulation.
- Connexion, création de compte et gestion du profil.
- Dashboard participant et dashboard intervenant.
- Dashboard administrateur avec statistiques.
- Gestion des thèmes, sessions, intervenants, participants et inscriptions.

## Flux d'inscription

```mermaid
flowchart TD
    A[Catalogue public] --> B[Détail d'une session]
    B --> C{Connecté comme participant ?}
    C -- Non --> D[Créer un compte ou se connecter]
    D --> B
    C -- Oui --> E{Session terminée ou déjà inscrit ?}
    E -- Oui --> F[Afficher l'état et les actions disponibles]
    E -- Non --> G{Capacité disponible ?}
    G -- Non --> H[Afficher session complète]
    G -- Oui --> I[Créer inscription dans une transaction]
    I --> J[Confirmer l'inscription]
```

Les wireframes et les transitions détaillées de chaque rôle restent à produire avec le Product Owner.