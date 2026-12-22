# Diagramme de classes

Le diagramme ci-dessous est un modèle métier initial pour la Plateforme de gestion de webinaires. Il décrit une cible de conception; ces classes et relations ne sont pas encore implémentées dans `src/`.

```mermaid
classDiagram
    direction TB
    class User {
        +id
        +name
        +email
        +password
        +role
    }
    class ParticipantProfile {
        +id
        +user_id
    }
    class SpeakerProfile {
        +id
        +user_id
        +bio
    }
    class Theme {
        +id
        +name
        +description
    }
    class WebinarSession {
        +id
        +theme_id
        +speaker_id
        +title
        +description
        +starts_at
        +duration
        +meeting_url
        +capacity
        +status
    }
    class Registration {
        +id
        +participant_id
        +session_id
        +status
        +registered_at
        +cancelled_at
    }
    User "1" --> "0..1" ParticipantProfile : profil
    User "1" --> "0..1" SpeakerProfile : profil
    Theme "1" --> "0..*" WebinarSession : categorise
    SpeakerProfile "1" --> "0..*" WebinarSession : anime
    ParticipantProfile "1" --> "0..*" Registration : effectue
    WebinarSession "1" --> "0..*" Registration : recoit
```

## Description et relations

- **User** porte l'identité de connexion et le rôle. Les rôles et leur gestion doivent être validés avant leur implémentation.
- **ParticipantProfile** et **SpeakerProfile** complètent le compte par les informations propres au profil concerné.
- **Theme** regroupe les sessions d'une même catégorie.
- **WebinarSession** représente la session programmée, son thème, son intervenant, sa date, sa durée, son lien, sa capacité et son état.
- **Registration** associe un participant à une session. Une contrainte de base de données doit empêcher les inscriptions actives en double.

Le nom `WebinarSession` est proposé pour éviter la confusion avec les sessions HTTP Laravel. Les champs, les statuts et les cardinalités sont à confirmer avant de créer les migrations.
