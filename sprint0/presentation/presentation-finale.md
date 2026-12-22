---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  :root { --text: #263445; --blue: #245b78; --light: #f3f6f8; --muted: #66717c; }
  section { font-family: Arial, sans-serif; color: var(--text); background: white; padding: 48px 64px; font-size: 24px; line-height: 1.4; }
  h1, h2, h3 { color: var(--text); }
  h1 { font-size: 48px; margin: 0 0 14px; }
  h2 { font-size: 34px; margin: 0 0 22px; padding-bottom: 10px; border-bottom: 2px solid var(--blue); }
  h3 { font-size: 23px; margin: 0 0 10px; color: var(--blue); }
  p, li { font-size: 22px; }
  li { margin: 8px 0; }
  strong { color: var(--blue); }
  table { width: 100%; border-collapse: collapse; font-size: 19px; }
  th { background: var(--blue); color: white; padding: 10px 14px; text-align: left; }
  td { padding: 10px 14px; border: 1px solid #d5dde3; }
  section::after { color: var(--muted); }
  section.title { color: white; background: var(--blue); }
  section.title h1, section.title h2, section.title strong { color: white; }
  section.title h2 { border: 0; }
  section.title::after { color: white; }
  .logos { position: absolute; top: 36px; right: 58px; display: flex; gap: 14px; }
  .logos img { height: 42px; max-width: 120px; object-fit: contain; }
  .identity p { margin: 4px 0; font-size: 19px; }
  .agenda { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .agenda div { padding: 14px 16px; border-left: 4px solid var(--blue); background: var(--light); font-size: 21px; }
  .agenda strong { margin-right: 10px; color: var(--blue); font-size: 23px; }
  .flow { display: flex; align-items: center; gap: 8px; margin: 12px 0; }
  .flow span { flex: 1; text-align: center; padding: 12px 8px; border: 1px solid #d5dde3; background: var(--light); font-size: 18px; }
  .flow b { color: var(--blue); }
  .note { color: var(--muted); font-size: 16px; }
---

<!-- _class: title -->
<!-- _paginate: false -->

<div class="logos">
  <img src="images/ofppt-logo.png" alt="Logo OFPPT">
  <img src="images/solicode-logo.png" alt="Logo SoliCode">
</div>

# PLATEFORME DE WEBINAIRES
## Gestion de webinaires multi-utilisateurs

**Découvrir · S’inscrire · Participer**

<div class="identity">
  <p><strong>Réalisé par :</strong>Asaas Soukayna</p>
  <p><strong>Encadré par :</strong> M. ESSARRAJ Fouad</p>
  <p><strong>Filière :</strong> Développement Mobile</p>
  <p><strong>Établissement :</strong> SoliCode · OFPPT</p>
  <p><strong>Année universitaire :</strong> 2026–2027</p>
</div>

---

## Sommaire

<div class="agenda">
  <div><strong>01</strong> Introduction</div>
  <div><strong>02</strong> Méthodologie de travail</div>
  <div><strong>03</strong> Branche fonctionnelle</div>
  <div><strong>04</strong> Branche technique</div>
  <div><strong>05</strong> Conception</div>
  <div><strong>06</strong> Réalisation</div>
  <div><strong>07</strong> Conclusion</div>
</div>

---

## 01 · Du problème à la solution

### La problématique

Comment organiser des webinaires et suivre les inscriptions sans disperser l’information entre plusieurs outils ?

- Des événements difficiles à retrouver.
- Des places et des inscriptions à suivre.
- Des intervenants et des sessions à coordonner.

### La réponse

Une **plateforme centralisée** qui relie visiteurs, participants, intervenants et administrateur.

---

## 01 · Objectifs du projet

| Objectif | Valeur apportée |
|---|---|
| **Centraliser** | Thèmes, webinaires et sessions au même endroit |
| **Faciliter la découverte** | Consultation et recherche des événements |
| **Simplifier la participation** | Inscription, annulation et accès à la session |
| **Maîtriser les places** | Suivi de la capacité disponible |
| **Piloter l’activité** | Tableau de bord et statistiques |

---

## 01 · Périmètre du MVP

| Domaine | Fonctionnalités **prévues** |
|---|---|
| Consultation | Liste, recherche et détails des webinaires |
| Organisation | Thèmes, webinaires, programmation des sessions |
| Personnes | Profils intervenants, gestion des participants |
| Inscriptions | Inscription, annulation, places disponibles |
| Pilotage | Tableau de bord, statistiques |

<p class="note">Ce tableau décrit la cible. L’état de réalisation figure dans la partie 06.</p>

---

## 02 · Méthodologie de travail

**Démarche itérative inspirée de Scrum** : avancer par incréments vérifiables.

<div class="flow">
  <span><b>1. Cadrage</b><br>Besoins et MVP</span>
  <span><b>2. Conception</b><br>UML et maquette</span>
  <span><b>3. Développement</b><br>Par fonctionnalité</span>
  <span><b>4. Validation</b><br>Critères et tests</span>
</div>

| Organisation | Rôle |
|---|---|
| Backlog | Prioriser les besoins |
| Sprint | Livrer un lot limité |
| Revue et rétrospective | Vérifier, puis ajuster |

---

## 03 · Acteurs et responsabilités

| Acteur | Responsabilités |
|---|---|
| **Visiteur** | Découvrir et consulter les webinaires. |
| **Participant** | S’inscrire, annuler et rejoindre les sessions. |
| **Intervenant** | Consulter ses sessions et suivre les participants. |
| **Administrateur** | Gérer les thèmes, sessions, intervenants et participants. |

---

## 03 · Parcours fonctionnels

### Participant
<div class="flow"><span>Rechercher</span><b>→</b><span>Consulter</span><b>→</b><span>S’inscrire</span><b>→</b><span>Rejoindre</span></div>

### Administrateur
<div class="flow"><span>Créer un thème</span><b>→</b><span>Créer un webinaire</span><b>→</b><span>Programmer et affecter</span><b>→</b><span>Suivre</span></div>

### Intervenant
<div class="flow"><span>Gérer son profil</span><b>→</b><span>Consulter ses sessions</span><b>→</b><span>Suivre les participants</span></div>

---

## 03 · Règles métier

| Règle | Condition |
|---|---|
| Accès | L’inscription nécessite un compte participant. |
| Capacité | Une session complète n’accepte plus d’inscriptions. |
| Unicité | Un participant ne peut avoir qu’une inscription active par session. |
| Annulation | Une annulation libère une place. |
| Statut | Une inscription peut être confirmée ou annulée. |
| Confidentialité | Le lien de connexion est réservé aux participants inscrits. |
| Autorisation | Un intervenant consulte uniquement ses propres sessions. |

---

## 04 · Architecture générale

<div class="flow">
  <span><b>Présentation</b><br>Interface publique et espaces par rôle</span>
  <b>⇄</b>
  <span><b>Application</b><br>Contrôles d’accès et règles métier</span>
  <b>⇄</b>
  <span><b>Données</b><br>Base relationnelle</span>
</div>

| Composant | Responsabilité |
|---|---|
| Authentification | Identifier l’utilisateur et son rôle |
| Catalogue | Thèmes, webinaires, recherche |
| Planification | Sessions et intervenants |
| Inscriptions | Capacité, inscription, annulation |
| Tableau de bord | Indicateurs issus des données |

---

## 04 · Technologies

| Domaine | Choix envisagé *(à confirmer)* |
|---|---|
| Backend | PHP, Laravel |
| Interface | Blade, Tailwind CSS, Alpine.js |
| Base de données | MySQL, migrations versionnées |
| Accès | Authentification Laravel, Policies |
| Qualité | PHPUnit ou Pest |

---

## 05 · Diagramme de classes UML

![Diagramme de classes de la plateforme de webinaires h:500](classes.svg)

---

## 05 · Relations entre les entités

| Relation | Cardinalité | Signification |
|---|---|---|
| Thème → Session | 1 — * | Un thème regroupe plusieurs sessions. |
| Intervenant → Session | 1 — * | Un intervenant anime plusieurs sessions. |
| Participant → Inscription | 1 — * | Un participant peut effectuer plusieurs inscriptions. |
| Session → Inscription | 1 — * | Une session peut recevoir plusieurs inscriptions. |

---

## 05 · Prototype d'interface

La [maquette HTML interactive](../docs/conception/maquettes/index.html) présente le catalogue, les filtres et des espaces de démonstration. Elle utilise des données fictives et ne communique pas avec le backend; elle est distincte de l'application Laravel, dont les fonctionnalités métier restent à développer.

---

## 06 · État d'avancement

| Élément | État actuel |
|---|---|
| Prototype HTML | Maquette interactive avec données de démonstration, sans backend. |
| Laravel 13 | Squelette initial et dépendance Sanctum présents. |
| Fonctionnalités métier | À développer : comptes, rôles, thèmes, sessions et inscriptions. |
| Tests | Deux tests d'exemple passent; tests métier à ajouter. |

La prochaine étape est de valider le modèle de données, configurer MySQL puis développer un premier parcours avec autorisations et tests.

---

## 07 · Conclusion

| Axe | Synthèse |
|---|---|
| **Bilan** | Une plateforme centralisée pour organiser et gérer les webinaires. |
| **Conception** | Modèle de classes structuré autour de cinq entités principales. |
| **Fonctionnalités** | Gestion des sessions, intervenants, participants et inscriptions. |
| **Perspectives** | Notifications, replays, évaluations et attestations. |

### Du besoin à une base de conception claire pour faire évoluer la plateforme.
