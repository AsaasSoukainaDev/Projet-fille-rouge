# Réalisation

## Stack technologique

La stack demandée vise une application Web maintenable et sécurisée pour gérer les webinaires. Le tableau distingue les exigences du projet de ce qui est déjà vérifié dans le dépôt.

### Technologies backend

- **PHP 8.5 et Laravel 13** : backend MVC; `src/composer.json` déclare Laravel `^13.0` et PHP `^8.3`.
- **Responsabilités Laravel** : Models, Controllers, Services, Form Requests et Policies séparent les données, l'orchestration HTTP, les règles métier, la validation et l'autorisation.
- **Laravel Sanctum** : dépendance `^4.5` installée pour l'authentification API; la configuration des routes et capacités reste à compléter.

### Technologies frontend

- **Tailwind CSS v4** : présent dans `src/package.json`; le build frontend reste à vérifier.
- **Preline UI** : demandé pour les composants d'interface; intégration non vérifiée.
- **JavaScript et Alpine.js** : interactions demandées; Alpine.js n'apparaît pas encore dans les dépendances observées.

### Base de données

- **MySQL 8.0** : base relationnelle cible pour les comptes, profils, thèmes, sessions et inscriptions; la connexion et les migrations métier restent à configurer.

### Outils et utilitaires externes

- **PHPUnit** : framework de tests configuré; les deux tests d'exemple du squelette passent, mais aucun test métier n'est encore écrit.
- **Git** : dépôt et branche `sprint0` utilisés pour versionner les documents et le squelette.
- **Mermaid et Markdown** : documentation des parcours, relations et architecture.

## Architecture du système

### Architecture MVC

Le modèle MVC répartit l'application en trois rôles :

- **Modèle** : représente les données et relations métier (utilisateurs, profils, thèmes, sessions et inscriptions).
- **Vue** : affiche les informations et reçoit les actions de l'utilisateur, au moyen des gabarits Blade.
- **Contrôleur** : reçoit une action, sollicite la logique métier et transmet le résultat à la vue.

```mermaid
flowchart LR
    U[Utilisateur] -->|action| V[Vue Blade]
    V -->|requête HTTP| C[Contrôleur]
    C -->|appel| S[Classe Service]
    S -->|lecture ou modification| M[Modèle Eloquent]
    M -->|données| S
    S -->|résultat| C
    C -->|données à afficher| V
    V -->|affichage HTML| U
```

_Figure 1 — Échange MVC : le contrôleur coordonne la vue, le service et le modèle lors d’une requête._

Dans le projet, MVC est fourni par Laravel : les routes associent une URL à un contrôleur. Le contrôleur reste **mince** : il valide l’entrée, appelle une classe Service qui porte le traitement métier, puis retourne une vue Blade ou une réponse d’erreur. Les modèles Eloquent représentent les tables MySQL et les vues Blade produisent le HTML envoyé au navigateur.

### Architecture 3-tiers

Cette architecture sépare l’application en couches qui communiquent de proche en proche :

- **Présentation** : gabarits Blade responsives (HTML5, CSS3/Tailwind, JavaScript) ; envoie les requêtes et affiche les réponses.
- **Logique métier** : contrôleurs minces et classes Service qui appliquent les règles du projet.
- **Accès aux données** : modèles Eloquent qui lisent et écrivent dans la base MySQL.

```mermaid
flowchart TB
    U[Utilisateur] --> P[Présentation<br/>Blade, HTML5, CSS3/Tailwind, JavaScript]
    P -->|requête HTTP| C[Contrôleur mince]
    C --> S[Logique métier<br/>Classe Service]
    S --> M[Accès aux données<br/>Modèles Eloquent]
    M <--> D[(Base MySQL)]
    M -->|résultat| S
    S -->|résultat| C
    C -->|vue Blade| P
    P -->|affichage| U
```

_Figure 2 — Les trois tiers séparent l’interface, le traitement des opérations et le stockage._

### Architecture globale

La cible est une plateforme Web de gestion de webinaires avec un catalogue public et des espaces sécurisés par rôle. Le code métier correspondant n'est pas encore implémenté dans le squelette observé.

```mermaid
flowchart LR
    U[Visiteur, participant, intervenant ou administrateur] <-->|interface| UI[Navigateur<br/>vues Laravel]
    UI -->|requête HTTP| R[Routes Laravel<br/>routes/web.php]
    R --> C[Controller]
    C --> P[Form Request et Policy]
    P --> S[Service métier]
    S --> M[Modèles Eloquent<br/>User, Theme, Session, Inscription]
    M <--> D[(Base MySQL)]
    S -->|résultat ou erreur 404| C
    C -->|vue Blade| UI
```

_Figure 3 — Architecture cible de la Plateforme de gestion de webinaires._

Le parcours d’une requête est le suivant :

1. Le navigateur demande une page publique ou une action protégée.
2. Laravel vérifie l'authentification puis la Policy correspondant au rôle et à la ressource.
3. La Form Request valide les données; le Controller délègue le cas métier au Service.
4. Le Service utilise les modèles Eloquent et MySQL, puis retourne une vue ou une réponse API.
5. Pour une inscription, le contrôle du doublon et de la capacité doit être effectué dans une transaction; cette fonctionnalité reste à développer et tester.
