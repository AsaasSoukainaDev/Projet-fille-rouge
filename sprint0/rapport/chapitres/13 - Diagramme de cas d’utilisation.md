# Diagramme de cas d'utilisation

Le diagramme présente les quatre acteurs et leurs principales interactions avec la Plateforme de gestion de webinaires. Les autorisations détaillées sont documentées dans la [matrice des permissions](../../docs/architecture/matrice-permissions.md).

## Acteurs

- **Visiteur :** consulte, recherche et filtre les sessions publiques; crée un compte.
- **Participant :** s'inscrit, annule, rejoint une session autorisée et gère son profil.
- **Intervenant :** consulte ses sessions et inscrits, démarre ou clôture ses sessions et gère son profil.
- **Administrateur :** gère les thèmes, sessions, intervenants, participants et inscriptions; consulte les statistiques.

## Diagramme

```mermaid
flowchart LR
    V[Visiteur] --> C[Consulter le catalogue]
    V --> F[Rechercher et filtrer par thème]
    V --> D[Consulter le détail d'une session]
    V --> A[Créer un compte]
    P[Participant] --> C
    P --> I[S'inscrire ou annuler]
    P --> J[Rejoindre une session autorisée]
    P --> PP[Gérer son profil]
    S[Intervenant] --> MS[Consulter ses sessions]
    S --> L[Consulter les inscrits de ses sessions]
    S --> ST[Démarrer ou clôturer ses sessions]
    S --> SP[Gérer son profil]
    AD[Administrateur] --> T[Gérer les thèmes]
    AD --> GS[Gérer les sessions et intervenants]
    AD --> GP[Gérer les participants]
    AD --> GI[Suivre les inscriptions]
    AD --> STAT[Consulter les statistiques]
```

## Lecture

La consultation publique est ouverte sans compte; l'inscription nécessite un participant authentifié. Les fonctions d'intervenant sont limitées à ses propres sessions. L'administrateur dispose des actions globales définies par ses permissions. Les détails d'authentification et de visibilité du lien restent à valider.
