# Processus 2TUP appliqué au projet

2TUP (*Two Tracks Unified Process*) sépare l'exploration fonctionnelle et l'étude technique tout en prévoyant leur convergence vers la réalisation. Pour cette plateforme, il sert de grille de travail; il ne remplace ni la validation du Product Owner ni le cycle Scrum.

```mermaid
flowchart LR
    F[Branche fonctionnelle] --> F1[Personas et besoins]
    F1 --> F2[Parcours et règles métier]
    F2 --> F3[Backlog et critères]
    T[Branche technique] --> T1[Stack Laravel et MySQL]
    T1 --> T2[Modèle de données et autorisations]
    T2 --> T3[Architecture et stratégie de tests]
    F3 --> C[Convergence : incrément produit]
    T3 --> C
    C --> V[Développement, tests et revue]
```

## Branche fonctionnelle

Elle étudie les quatre rôles, les parcours de découverte et d'inscription, la gestion des sessions, les cas d'annulation et les règles de capacité. Les sources actuelles sont le prompt, les personas et le backlog; des entretiens utilisateurs restent à réaliser.

## Branche technique

Elle étudie Laravel MVC, les entités relationnelles, la sécurité par Policies, Sanctum pour l'API, la concurrence sur les inscriptions et la couverture PHPUnit.

## Convergence

Une User Story est prête à être réalisée lorsque son besoin, ses critères d'acceptation, ses dépendances et la conception technique nécessaire sont suffisamment clairs. L'incrément est ensuite testé et présenté au Product Owner.