# Product Backlog — Plateforme de gestion de webinaires

## 1. Règles du backlog

Ce backlog traduit la [Vision Produit](../docs/produit/vision-produit.md), les [Personas](../docs/analyse/personas.md) et le [cahier de cadrage](../docs/cadrage/note-cadrage.md) en travail priorisable. Les User Stories suivent INVEST, sont ordonnées avec MoSCoW et estimées en Story Points de Fibonacci (1, 2, 3, 5, 8). Priorités et estimations restent à valider par le Product Owner.

**État du projet :** le dépôt possède un squelette Laravel 13 avec Sanctum, Tailwind CSS v4 et deux tests d'exemple réussis. La connexion MySQL, Alpine.js, Preline et les fonctionnalités métier ne sont pas encore configurés ou implémentés. Les tests existants ne valident pas les règles métier des webinaires.

## 2. Epics

1. **Fondations et sécurité :** environnements, schéma MySQL, authentification, rôles, API Sanctum et tests.
2. **Découverte publique :** catalogue, recherche, filtres et détails des sessions.
3. **Gestion de la plateforme :** thèmes, sessions, intervenants, participants, inscriptions et statistiques.
4. **Participant :** profil, inscription, annulation, historique et accès aux sessions.
5. **Intervenant :** sessions attribuées, inscrits et transitions de statut.

## 3. Liste des User Stories (MoSCoW)

### Must Have — Indispensable

| ID | User Story | Critères d'acceptation résumés | Epic | Points |
|---|---|---|---|---:|
| US-01 | En tant que visiteur, je veux consulter les sessions publiées afin de découvrir les webinaires à venir. | Seules les sessions visibles au public sont listées; chaque ligne affiche titre, thème, date et statut. | Découverte publique | 3 |
| US-02 | En tant que visiteur, je veux rechercher et filtrer par thème afin de trouver une session pertinente. | La recherche et le filtre actualisent les résultats; un état vide est affiché si aucun résultat ne correspond. | Découverte publique | 3 |
| US-03 | En tant que visiteur, je veux consulter le détail d'une session afin de décider si elle m'intéresse. | Le détail présente description, thème, intervenant, date, durée, capacité/disponibilité et statut. | Découverte publique | 2 |
| US-04 | En tant que visiteur, je veux créer un compte participant afin de pouvoir m'inscrire aux sessions. | Le compte est validé et créé avec le rôle participant; les données sensibles ne sont pas exposées. | Comptes et accès | 5 |
| US-05 | En tant qu'utilisateur, je veux me connecter et me déconnecter afin d'accéder à mon espace autorisé. | L'accès nécessite des identifiants valides; les routes et écrans sont protégés selon le rôle. | Comptes et accès | 5 |
| US-06 | En tant qu'administrateur, je veux créer et gérer les thèmes afin de classer les sessions. | CRUD disponible; les validations sont affichées et les suppressions préservent l'intégrité des sessions liées. | Gestion des webinaires | 3 |
| US-07 | En tant qu'administrateur, je veux créer et gérer les profils d'intervenants afin de les affecter aux sessions. | Un intervenant est associé à un compte; ses informations apparaissent sur ses sessions publiques. | Gestion des webinaires | 5 |
| US-08 | En tant qu'administrateur, je veux créer et gérer les sessions afin de programmer les webinaires. | Une session contient titre, description, thème, intervenant, date, durée, lien, capacité et état validés. | Gestion des webinaires | 5 |
| US-09 | En tant qu'administrateur, je veux gérer les participants et leurs inscriptions afin d'assurer le suivi de la plateforme. | La liste permet de retrouver un participant et ses inscriptions; chaque action est réservée à l'administrateur. | Gestion des webinaires | 5 |
| US-10 | En tant que participant, je veux m'inscrire à une session disponible afin de réserver ma place. | Une inscription active unique est créée; une session terminée, complète ou déjà réservée refuse le doublon; la capacité n'est jamais dépassée, y compris lors de demandes concurrentes. | Inscriptions | 8 |
| US-11 | En tant que participant, je veux annuler mon inscription afin de libérer ma place si je ne peux plus venir. | Seule sa propre inscription annulable peut être annulée; la place redevient disponible selon la règle validée. | Inscriptions | 3 |
| US-12 | En tant que participant inscrit, je veux rejoindre la session afin d'assister au webinaire. | Le lien est proposé au participant autorisé au moment défini par la règle d'accès; les visiteurs non inscrits ne reçoivent pas l'accès privé. | Inscriptions | 3 |
| US-13 | En tant qu'intervenant, je veux consulter mes sessions et leurs inscrits afin de préparer leur animation. | Seules ses sessions et les inscriptions correspondantes sont accessibles. | Gestion des webinaires | 3 |
| US-14 | En tant qu'intervenant, je veux démarrer et clôturer ma session afin d'en refléter le déroulement. | Il ne peut modifier que ses sessions; seules les transitions autorisées sont acceptées; une session terminée n'accepte plus d'inscription. | Gestion des webinaires | 5 |
| US-15 | En tant qu'utilisateur, je veux consulter et modifier mon profil afin de maintenir mes informations à jour. | Un utilisateur ne modifie que son profil; les champs validés sont enregistrés sans changer son rôle. | Comptes et accès | 3 |
| US-16 | En tant qu'administrateur, je veux consulter un tableau de bord statistique afin de suivre l'activité de la plateforme. | Les indicateurs affichés sont cohérents avec les données et réservés au rôle administrateur. | Pilotage | 5 |
| US-17 | En tant que développeur, je veux configurer les environnements MySQL de développement et de test afin d'exécuter l'application et ses tests sur des données séparées. | Connexions configurables par environnement; aucun secret n'est versionné; la connexion peut être vérifiée par une commande documentée. | Fondations et sécurité | 2 |
| US-18 | En tant que développeur, je veux créer les migrations métier versionnées afin de reproduire le schéma de la plateforme. | Migrations pour comptes/rôles, profils, thèmes, sessions et inscriptions; clés étrangères valides; capacité positive; unicité participant/session; migrations exécutables sur la base de test. | Fondations et sécurité | 8 |
| US-19 | En tant que client API autorisé, je veux m'authentifier avec Sanctum afin d'utiliser les endpoints protégés. | Endpoints privés documentés; requêtes non authentifiées refusées; Policies appliquées; aucune donnée privée n'est retournée sans autorisation. | Fondations et sécurité | 5 |
| US-20 | En tant qu'utilisateur, je veux une interface responsive avec une navigation adaptée à mon rôle afin d'utiliser la plateforme sur mobile et bureau. | Layout public et espaces authentifiés distincts; navigation clavier utilisable; Tailwind, Preline et Alpine configurés et compilés. | Fondations et sécurité | 3 |
| US-21 | En tant qu'équipe, je veux des tests PHPUnit pour les parcours et règles métier prioritaires afin d'éviter les régressions. | Tests couvrant permissions, CRUD, doublons, capacité concurrente, session terminée, annulation et isolation des données; `php artisan test` passe. | Fondations et sécurité | 8 |

### Should Have — Important

| ID | User Story | Critères d'acceptation résumés | Epic | Points |
|---|---|---|---|---:|
| US-22 | En tant que participant, je veux consulter l'historique et l'état de mes inscriptions afin de suivre mes réservations. | Seules ses propres inscriptions sont affichées avec session, date et état. | Pilotage | 3 |
| US-23 | En tant qu'intervenant, je veux mettre à jour les informations autorisées de mon profil afin de présenter mon activité. | Les modifications ne touchent ni son rôle ni les profils d'autres utilisateurs. | Comptes et accès | 2 |
| US-24 | En tant qu'administrateur, je veux filtrer les listes de sessions et d'inscriptions afin de retrouver rapidement un enregistrement. | Les filtres préservent les permissions et affichent un état sans résultat. | Pilotage | 3 |

### Could Have — Facultatif

- **US-25 — Notifications par courriel (Epic 4, 5 pts) :** En tant que participant, je veux recevoir une confirmation ou une annulation par courriel afin de garder une trace de ma réservation. **Critères :** message envoyé seulement après succès de l'opération; échec d'envoi géré sans perdre l'inscription; contenu et infrastructure validés par le Product Owner.
- **US-26 — Export des inscrits (Epic 3, 3 pts) :** En tant qu'administrateur, je veux exporter la liste des inscrits d'une session afin de préparer l'accueil. **Critères :** export limité aux données nécessaires; réservé aux rôles autorisés; format et champs à confirmer.

### Won't Have — Non prévu dans le périmètre initial

- Hébergement ou diffusion vidéo en direct par la plateforme.
- Paiement en ligne et application mobile native.
- Liste d'attente et recommandations automatiques; elles pourront être réexaminées après validation du MVP.

Ces éléments pourront être reconsidérés avec le Product Owner.

## 4. Règles métier transversales

- Chaque rôle est autorisé côté serveur via les Policies; cacher un lien dans l'interface ne suffit pas.
- Un participant ne possède qu'une inscription active par session.
- Les inscriptions actives ne dépassent jamais la capacité maximale, y compris si plusieurs demandes arrivent simultanément.
- Une session terminée refuse les nouvelles inscriptions.
- Un intervenant ne gère que ses propres sessions.
- L'annulation libère une place; le délai d'annulation et la réinscription après annulation restent à définir.

## 5. Questions à trancher avec le Product Owner

- Les visiteurs ne voient-ils que les sessions publiées ? Qui décide de la publication ?
- Le démarrage et la clôture suivent-ils un état précis, et qui peut corriger un état erroné ?
- Quand le lien de connexion devient-il visible pour les inscrits ?
- Quelles statistiques et informations personnelles sont nécessaires ?
- Faut-il confirmer l'inscription par courriel ? Quelle est la politique d'annulation ?

## 6. Validation et estimation

Ce backlog contient 26 User Stories proposées : 21 Must Have (92 points), 3 Should Have (8 points) et 2 Could Have (8 points), soit 108 Story Points indicatifs. Ces points expriment un effort relatif, pas une durée ni un engagement de livraison. Le Product Owner pourra modifier les priorités, critères et estimations avant la planification de chaque sprint.