# Sprint 0 — Cadrage, conception et préparation technique

## 1. Informations générales

- **Projet :** Plateforme de gestion de webinaires
- **Product Owner :** le formateur
- **Équipe :** l'apprenant
- **Dates et durée :** à définir avec le Product Owner
- **Statut :** proposition à planifier et valider
- **Branche :** `sprint0`

## 2. Objectif du Sprint

Valider le périmètre initial des quatre rôles, préciser les règles d'inscription et d'autorisation, préparer les parcours et le modèle de données, puis confirmer l'environnement Laravel/MySQL avant de commencer les fonctionnalités.

## 3. Travaux proposés

### Cadrage et analyse

- Confirmer les responsabilités de l'administrateur, de l'intervenant, du participant et du visiteur.
- Valider la création de compte, l'authentification et le rôle attribué à chaque nouvel utilisateur.
- Décider des états d'une session, de la publication, de l'accès au lien et de l'annulation d'inscription.
- Confirmer les données de profils et les statistiques réellement nécessaires.

### Produit et conception

- Ordonner le backlog selon la valeur et les dépendances.
- Définir le modèle conceptuel User, Theme, Session, Inscription et profils.
- Produire les parcours et wireframes du catalogue public et des quatre espaces.
- Faire relire les règles et maquettes par le Product Owner.

### Préparation technique

- Vérifier la compatibilité effective de PHP 8.5, Laravel 13, Composer et MySQL 8.0 dans l'environnement.
- Définir les routes Web/API, l'authentification Sanctum et les Policies par rôle.
- Créer le squelette Laravel, les configurations d'environnement et migrations initiales dans une tâche de développement dédiée après validation.
- Préparer les conventions PHPUnit et les scénarios de tests critiques : permissions, doublons et capacité concurrente.

## 4. Livrables attendus

- Cadrage et vision relus par le Product Owner.
- Personas et besoins confirmés.
- Backlog priorisé et premières stories affinées.
- Parcours et wireframes des principaux écrans.
- Modèle de données et matrice des permissions validés.
- Environnement de développement Laravel/MySQL vérifié, si les prérequis sont disponibles.

## 5. Definition of Done proposée

- Les quatre rôles et leurs permissions sont documentés et revus.
- Les règles d'inscription, d'annulation, de capacité et de statut ne comportent plus d'ambiguïtés bloquantes.
- Le backlog du premier incrément est ordonné et comporte des critères d'acceptation vérifiables.
- Le schéma initial et les parcours principaux sont examinés avec le Product Owner.
- Les versions et commandes réellement utilisées sont consignées; aucun secret n'est ajouté au dépôt.
- Les décisions, retours et travaux reportés sont notés après la revue.

## 6. Revue du Sprint

- **Décision du Product Owner :** à compléter après la revue.
- **Retours :** à compléter.
- **Actions restantes :** à compléter.