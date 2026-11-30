# North Car — Gestion des rendez-vous d’un garage

[Français](#français) · [English](#english)

## Français

**Abdelkarim Rezgui · Projet de formation Concepteur Développeur d’Applications · 2023–2024**

### Le besoin

North Car est un projet d’équipe réalisé en formation à partir d’un cahier des charges simulant la demande d’un garage. Le besoin était de centraliser les rendez-vous pour réduire les appels et mieux organiser le planning des techniciens. Le parcours de garage solidaire ajoutait un second type de réservation : permettre aux adhérents de réserver un poste de travail pour réparer eux-mêmes leur véhicule.

### Architecture

```mermaid
flowchart TD
    A["Angular · interface utilisateur"] -->|API REST et JSON| B["Spring Boot · logique applicative"]
    B -->|Spring Data JPA| C["MySQL · persistance"]
```

### Du cahier des charges à l’implémentation

| Besoin du projet | Application réalisée |
| --- | --- |
| Prévoir un créneau en fonction de la durée d’une intervention | L’application proposait automatiquement un créneau de rendez-vous en tenant compte de la durée de l’intervention. |
| Réserver une ressource pour le garage solidaire | Les postes de travail (box) et les réservations figuraient dans le modèle. La création et la consultation des box étaient illustrées côté API. |
| Gérer les profils et les accès | Le parcours d’inscription et de connexion était présenté, avec hachage des mots de passe et authentification par JWT. |

### Ce que j’ai réalisé

- **Conception.** J’ai traduit les besoins en écrans, du zoning au prototype de navigation dans Figma. J’ai modélisé les utilisateurs, véhicules, réservations et postes de travail du garage (box), puis décliné le modèle conceptuel en schéma relationnel.
- **API et persistance.** J’ai développé une API REST avec Spring Boot et utilisé Spring Data JPA pour isoler l’accès à MySQL. Le contrôleur des box illustre cette séparation : il expose les opérations de création et de consultation, tandis que le dépôt JPA gère la persistance.
- **Inscription et accès.** Nous avons mis en place une authentification sans session côté serveur avec Spring Security. Le backend utilise BCrypt pour le hachage des mots de passe et un filtre JWT pour traiter le jeton envoyé dans l’en-tête d’autorisation.
- **Intégration.** J’ai relié l’interface Angular à l’API Java et documenté l’environnement avec Docker Compose. La configuration des échanges entre le front-end, l’API et MySQL faisait partie des difficultés rencontrées.

### Ce que les tests couvrent

La soutenance présente deux tests backend avec **JUnit, Mockito et MockMvc** : la création d’un box doit renvoyer un statut **201**, et la consultation d’une liste vide doit renvoyer **200** avec un tableau JSON vide. Le plan de tests inclut aussi Jasmine côté Angular et des vérifications d’API avec Postman.

North Car est un projet de formation. La réduction du temps d’attente et des appels faisait partie des objectifs. La présentation ne fournit pas de mesures d’usage en garage ni de preuve d’un déploiement en production. Elle décrit la chaîne CI/CD envisagée avec GitHub Actions.

### Soutenance commentée

| Diapositives | Ce que j’explique |
| --- | --- |
| 3–4 · Besoin métier | Pourquoi centraliser les rendez-vous et comment distinguer les interventions planifiées par le garage des réservations de postes par les adhérents. |
| 5–6 · Organisation du projet | Comment l’équipe a structuré le travail en sprints de deux semaines, avec Trello pour le suivi et GitHub pour le code. |
| 9 · Parcours utilisateur | Comment le zoning et le wireframe fixent la structure des écrans, puis comment le prototype Figma sert à simuler la navigation avant l’intégration. |
| 11–15 · Modèle de données | Comment les utilisateurs, véhicules, réservations et ressources deviennent des entités reliées, puis des tables MySQL. Séparer les postes de travail de leurs réservations évite de répéter les informations du poste. |
| 16–24 et 28–30 · Architecture et authentification | Comment Angular échange du JSON avec Spring Boot, comment le contrôleur des postes s’appuie sur JPA, et ce qui se passe lors de l’inscription puis de la connexion avec BCrypt et JWT. |
| 31–33 · Vérification de l’API | Comment les tests MockMvc simulent la couche d’accès aux données et vérifient le statut HTTP et le JSON renvoyés pour la création et la consultation de postes de travail. |
| 34–37 · Environnement et bilan | Comment Docker Compose aide à reproduire l’environnement et quelles étapes GitHub Actions devait automatiser. La présentation revient aussi sur les difficultés d’intégration entre Angular, Spring Boot et MySQL. |

**Code source** · [Interface Angular](https://github.com/Arzgui/garageFront) · [API Spring Boot](https://github.com/Arzgui/garageBack)

---

## English

**Abdelkarim Rezgui · Application Developer training project · 2023–2024**

### The operational need

North Car was a team training project based on a brief simulating a garage’s requirements. The goal was to centralise bookings to reduce phone calls and make technicians’ schedules easier to organise. The community garage also introduced a second booking workflow, allowing members to reserve a work bay to repair their own vehicles.

### Architecture

```mermaid
flowchart TD
    A["Angular · user interface"] -->|REST API and JSON| B["Spring Boot · application logic"]
    B -->|Spring Data JPA| C["MySQL · persistence"]
```

### From requirements to implementation

| Project requirement | Implemented application |
| --- | --- |
| Find a slot based on the duration of a repair | The application automatically suggested an appointment slot based on the duration of the repair. |
| Reserve a resource for the community garage | The model included work bays and bookings. The API examples showed how to create and list work bays. |
| Manage user profiles and access | The presentation showed registration and sign-in, with password hashing and JWT authentication. |

### My contributions

- **Design.** I translated requirements into screens, from initial layouts to a navigation prototype in Figma. I modelled users, vehicles, bookings and garage work bays, then converted the conceptual model into a relational schema.
- **API and persistence.** I built a REST API with Spring Boot and used Spring Data JPA to isolate MySQL access. The work bay controller illustrates this separation: it exposes create and list operations, while the JPA repository handles persistence.
- **Registration and access.** We implemented stateless authentication with Spring Security. The backend uses BCrypt for password hashing and a JWT filter to process the token sent in the authorisation header.
- **Integration.** I connected the Angular interface to the Java API and documented the environment with Docker Compose. Configuring communication between the front end, API and MySQL was one of the project’s challenges.

### What the tests cover

The project presentation shows two backend tests using **JUnit, Mockito and MockMvc**. Creating a work bay should return **201**, and listing work bays with no records should return **200** with an empty JSON array. The test plan also includes Jasmine for Angular and API checks with Postman.

North Car was a training project. Reducing waiting times and phone calls was a project goal. The presentation contains no figures from garage usage or evidence of a production deployment. It outlines the planned CI/CD workflow with GitHub Actions.

### Project presentation walkthrough

| Slides | What I explain |
| --- | --- |
| 3–4 · Business need | Why centralised booking helps the garage and how technician appointments differ from work bay bookings made by members. |
| 5–6 · Project organisation | How the team organised work into two-week sprints, using Trello to track tasks and GitHub for the code. |
| 9 · User journey | How initial layouts and wireframes establish the screen structure, and how the Figma prototype helps explore navigation before integration. |
| 11–15 · Data model | How users, vehicles, bookings and resources become related entities and then MySQL tables. Keeping work bays and bookings separate avoids repeating work bay details. |
| 16–24 and 28–30 · Architecture and authentication | How Angular exchanges JSON with Spring Boot, how the work bay controller uses JPA, and how registration and sign-in use BCrypt and JWT. |
| 31–33 · API verification | How MockMvc tests mock the data access layer and check HTTP statuses and JSON responses for work bay creation and listing. |
| 34–37 · Environment and lessons learned | How Docker Compose helps reproduce the environment, what GitHub Actions was intended to automate, and what made Angular, Spring Boot and MySQL integration challenging. |

**Source code** · [Angular front end](https://github.com/Arzgui/garageFront) · [Spring Boot API](https://github.com/Arzgui/garageBack)
