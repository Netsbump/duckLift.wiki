<a name="wiki-top"></a>

Bienvenue sur le Wiki de DuckLift

DuckLift est une application web et mobile conçue pour simplifier et améliorer la visualisation et le suivi des programmes d'haltérophilie pour les membres de mon club. Cette application permet aux athlètes de consulter facilement leurs programmes, leurs progressions et de recevoir des annonces du coach via l'application mobile. Le coach pourra paramétrer et définir les entrainements via l'application web. 

Ce projet vise à enrichir ma maîtrise de certaines technologies en consolidant mes compétences existantes et en en explorant de nouvelles.

# 1. Vue d'Ensemble du Projet

## Objectif du Projet
Le projet est la réalisation d'un projet complet incluants : la conception logiciel, le design ui/ux, le front-end, le backend, la persistance des données en incluant les divers tests et respectant la sécurité des informations des utilisateurs.

## Contraintes Techniques
La Web App doit être full responsive et intégrer les normes d'accessibilité. Elle doit être supporté sur les principaux navigateurs. 
L'application mobile doit être distribué sur les plateformes iOS et Android. On aura donc essentiellement un rendu mobile, mais il faudra aussi garder en tête qu'un affiche sur tablette est possible.

## Public Cible 
Le public cible sont les membres de mon club d'haltérophilie (Athlètes) et le Coach de ce club.

## Fonctionnalités Principales

### <ins>Page Principale</ins>
- **Visualisation de la Programmation d'Entraînement (Journal d’entraînements)**
  - Détails des exercices, pourcentages de travail et répétitions.

### <ins>Tableau de Bord des Athlètes (App Mobile Only)</ins>
- **Page Profil des Athlètes**
  - Profils détaillés avec nom, prénom, poids, taille, âge, et catégorie.
- **Page de Saisie et Visualisation des Max**
  - Adaptation automatique de la programmation aux fiches des athlètes.
  - Calcul automatique pour les montées en charge (par exemple, de 80% à 95%).
- **Page Calculateur de Charges**
  - Outil pour calculer les charges basées sur les pourcentages des maxima.

### <ins>Tableau de Bord du Coach (Web App Only) </ins>
- **Accès aux Fiches des Athlètes**
  - Filtres par poids, maxima, catégories, sexe.
- **Création et visualisation d'une Bibliothèque d'Exercices**
  - Interface pour élaborer, consulter et gérer une bibliothèque d'exercices.
- **Planification et visualisation des entrainements**.
  - Interface pour consulter un planning avec une visualisation jour/semaine/mois des entrainements prévus pour les athlètes
- **Vie du club**
  - Interface pour publier des annonces concernant le club (compétitions à venir, informations générales...)

### <ins>Page Réglages </ins>
- **Deconnexion**
- **FAQ**
- **Aide**
- **Gestion du Compte**
  - Téléchargement des données personnelles.
  - Suppression du compte.
- **Changement de Mot de Passe**

### <ins>Notifications et Annonces </ins>
- **Page Messages et Annonces Importants du Coach**
  - Fonctionnalité de suivi des lectures "vu par".
- **Annonces de Nouvelles Programmations d'Entraînement**
  - Alertes pour les nouveaux programmes disponibles.

## Fonctionnalités futures

- **Mode Hors Ligne**
  - Accès aux fonctionnalités sans connexion internet.
- **Suivi de la Progression**
  - Graphiques et visualisations pour suivre les progrès.
- **Chat Intégré du Club**
  - Communication en direct entre les membres.
- **Light/Dark Mode**
  - Adaptation de l'interface utilisateur pour confort visuel.
- **Choix de la Langue**
  - Personnalisation linguistique de l'application.
- **Envoi d'Emails** 
  - Pour les invitations et notifications.
- **Création d'Événements** 
  - Interface pour saisir les informations de l'événement (titre, description, date, lieu).

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 2. Planification et Roadmap

- [X] Création de user stories 
- [X] Schéma de conception de l'architecture de l'application simplifié
- [X] Modélisation des données
- [ ] Wireframes
- [ ] Elaboration d'un backlog produit et utilisation de GitHub Projects.
- [X] Creation des repos GitHub
- [ ] Dev Front Web App (Coach)
- [ ] Dev Back 
- [ ] Dev Front Mobile App (Athlètes)
- [ ] Tests
- [ ] Déploiement
- [ ] Livraison

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 3. Conception Technique

## User Stories 

### <ins>Authentification</ins>

En tant qu'athlète ou coach, je veux pouvoir créer un compte et me connecter facilement, afin de pouvoir accéder aux informations d'entraînement et à mes progrès personnels.

### <ins>Visualisation de la Programmation d'Entraînement</ins>

En tant qu'athlète, je veux voir la programmation d'entraînement du jour publiée par le coach, afin que je sache quel entraînement effectuer à chaque session.

### <ins>Page Profil des Athlètes</ins>

En tant qu'athlète, je veux pouvoir visualiser et mettre à jour mon profil (poids, taille, âge, catégorie), afin de suivre mes progrès et m'assurer que la programmation est adaptée à mes besoins.

### <ins>Journal d'Entraînement et Planification pour le Coach</ins>

En tant que coach, je veux pouvoir enregistrer et planifier les exercices, poids et répétitions pour mes athlètes, afin de gérer efficacement leur progression.

### <ins>Page de Messages et Annonces du Coach</ins>

En tant qu'athlète, je veux recevoir des annonces et messages importants du coach, afin de rester informé des mises à jour et des conseils.

### <ins>Tableau de Bord du Coach</ins>

En tant que coach, je veux avoir un tableau de bord pour accéder aux bibliothèques d'entraînements et aux fiches des athlètes, afin de gérer plus efficacement l'entraînement de mon équipe.

### <ins>Notifications et Annonces</ins>

En tant qu'athlète, je veux recevoir des notifications pour les mises à jour importantes, les messages et les nouvelles programmations, afin de ne rien manquer d'important.

### <ins>Programmation Personnalisée</ins>

En tant qu'athlète, je veux que la programmation s'adapte automatiquement à ma fiche (pour les poids), pour que je puisse optimiser mon entraînement en fonction de mes capacités actuelles.

### <ins>Calculateur de Charges</ins>

En tant qu'athlète, je veux un outil pour calculer les charges optimales basées sur les pourcentages de mes maxima, afin de maximiser mon entraînement en toute sécurité.

### <ins>Page de Saisie et Visualisation des Max</ins>

En tant qu'athlète, je veux pouvoir saisir et visualiser mes maxima pour chaque mouvement technique de l'haltérophilie, afin que le calculateur de charge puisse ajuster automatiquement les poids en fonction de ma programmation.

***

## Architecture du Système (à revoir)

```markdown
+-------------------+       +-------------------+       +-------------------+
|                   |       |                   |       |                   |
|    Frontend       |       |     Backend       |       |  Base de Données  |
|                   |       |                   |       |                   |
|  - React Native   |       |  - .NET Core API  |       |  - PostgreSQL     |
|  - Expo           |       |                   |       |                   |
|                   |       |                   |       |                   |
+-------------------+       +-------------------+       +-------------------+
         |                          |                           |
         | HTTP/HTTPS               | TCP/IP                    |
         | RESTful API              | SQL Queries               |
         |------------------------->|-------------------------->|
```

***

# Modélisation des Données

## Conception préliminaire de la base de données et des modèles de données

### Users
- `user_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `email`: VARCHAR
- `password_hash`: VARCHAR
- `role`: ENUM('athlete', 'coach')
- `created_at`: TIMESTAMP
- `last_login`: TIMESTAMP

### Profiles
- `profile_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `user_id`: INT, FOREIGN KEY REFERENCES Users(user_id)
- `full_name`: VARCHAR
- `birth_date`: DATE
- `weight`: DECIMAL
- `height`: DECIMAL
- `category`: VARCHAR

### Workouts
- `workout_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `coach_id`: INT, FOREIGN KEY REFERENCES Users(user_id)
- `title`: VARCHAR
- `description`: TEXT
- `date_published`: DATE

### Exercises
- `exercise_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `workout_id`: INT, FOREIGN KEY REFERENCES Workouts(workout_id)
- `name`: VARCHAR
- `sets`: INT
- `reps`: INT
- `weight`: DECIMAL

### PerformanceRecords
- `record_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `user_id`: INT, FOREIGN KEY REFERENCES Users(user_id)
- `exercise_id`: INT, FOREIGN KEY REFERENCES Exercises(exercise_id)
- `achieved_reps`: INT
- `achieved_weight`: DECIMAL
- `date`: DATE

### Announcements
- `announcement_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `coach_id`: INT, FOREIGN KEY REFERENCES Users(user_id)
- `message`: TEXT
- `date_published`: TIMESTAMP

### Notifications
- `notification_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `user_id`: INT, FOREIGN KEY REFERENCES Users(user_id)
- `message`: TEXT
- `is_read`: BOOLEAN
- `date_created`: TIMESTAMP

### MaxLifts 
- `maxlift_id`: INT, PRIMARY KEY, AUTO_INCREMENT
- `user_id`: INT, FOREIGN KEY REFERENCES Users(user_id)
- `exercise_name`: VARCHAR
- `max_weight`: DECIMAL
- `date_recorded`: DATE

## Relations

- Un `User` peut avoir un `Profile`.
- Un `Coach` peut publier plusieurs `Workouts`.
- Un `Workout` contient plusieurs `Exercises`.
- Un `User` peut avoir plusieurs `PerformanceRecords` pour différents `Exercises`.
- Un `Coach` peut créer plusieurs `Announcements`.
- Un `User` peut recevoir plusieurs `Notifications`.
- Un `User` peut avoir plusieurs `MaxLifts` pour différents `Exercises`.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 4. Interface Utilisateur et UX

## Wireframes 

A venir : inclure des images de wireframes et/ou de maquettes. Ajout d'un lien vers Figma.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 5. Développement

Environnement de Développement : VsCode

## Guidelines 
Fournir des détails sur les standards de codage et les meilleures pratiques adoptées. (guides de style de code, des conventions de nommage)

## Intégration des Technologies 
- Front-End : React, React Router, React Native, TypeScript, Expo, Chakra UI, TanStack Query, pandaCSS, React Paper (ou MUI), Storybooks, Zustand (state) et Immer, Library Mouse Events, Touch Event : https://use-gesture.netlify.app/ 
- Back-End : .NET, Entity Framework Core, LINQ, Duende Identity Server.
- Base de Données : PostgreSQL.
- CI/CD : Docker, Docker Compose, GitHub Actions (Ou Jenkins).
- Gestion de projet : Github projects
- Qualité du Code : Eslint, Prettier, SonarQube.

## Back-End : .NET (à revoir)
  - Intégration des Design Patterns : Utilisation de modèles tels que Repository, Unit of Work, Singleton, et Factory pour structurer le code de manière efficace et maintenable.
  - API et Logique Métier : Développement de l'API (RESTful) en .NET, implémentation de la logique métier, utilisation de LINQ pour les interactions avec la base de données.
  - Authentification : Intégration de Duende Identity Server pour la gestion de l'authentification et de l'autorisation.

## Front-End App mobile : React Native

  - Interface Utilisateur (Athlètes) : Construction des vues en React Native, en utilisant des composants pour un design réactif et accessible.
  - Intégration avec le Back-End : Connexion du front-end au back-end via les API RESTful.
  - Accessibilité : RGAA 

## Front-end Wep App : React 

  - Interface Utilisateur (Coach) : Construction des vues en React, en utilisant des composants pour un design réactif et accessible.
  - Intégration avec le Back-End : Connexion du front-end au back-end via les API RESTful.
  - Accessibilité : RGAA 

## Sécurité

  - Sécurité : Assurer la sécurité des données utilisateur et des communications entre le client et le serveur. Définition des méthodes et outils utilisés pour sécuriser l'application dans la documentation.
  - Authentification / Autorisation : Intégration de Duende Identity Server pour l'authentification et l'autorisation.

## Performance

  - Techniques et outils utilisés pour le profiling et l'optimisation des performances.
  - Approches pour assurer des temps de réponse rapides et une utilisation efficace des ressources.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 6. Tests et Assurance Qualité

## Stratégie de Test
Élaborez sur les types de tests effectués et comment ils sont intégrés dans le processus de développement.

## Outils de Test
- Tests Unitaires :  Utilisation des frameworks comme xUnit ou NUnit (pour le Back-end) et Jest ou React Testing Library pour les composants Front-End.
- Tests d'Intégration : Vérification de l'interaction entre différents modules et services.
- Tests E2E : Utilisation Playwright pour simuler des scénarios utilisateur complets

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 7. Déploiement et Maintenance

## Processus de Déploiement : 
  - CI/CD : Mise en place d'un pipeline d'intégration continue et de déploiement continu avec GitHub Actions (ou Jenkins).
  - Stratégies de Déploiement : Déployer l'application sur des plateformes cloud telles que Heroku, Vercel ou Netlify.

## Environnements de Staging et Production : 

  - Définition : L'environnement de staging, ou de préproduction, est une réplique exacte de l'environnement de production. Il est utilisé pour tester      les codes, les mises à jour ou les nouvelles fonctionnalités dans des conditions presque identiques à celles de l'environnement de production.
  - Objectif : Le but principal est de valider le logiciel dans un environnement qui simule étroitement le monde réel ou la production. Cela permet de détecter et de corriger les bugs, les problèmes de performance ou tout autre problème avant que le logiciel ne soit déployé en production.
  - Tests : Les tests dans l'environnement de staging peuvent inclure des tests d'intégration, des tests de charge et de performance, et des tests d'acceptation utilisateur.

## Monitoring et Logging : 

  - [ ] Systèmes de monitoring et de logging mis en place.
  - [ ] Stratégies pour surveiller la santé de l'application et détecter rapidement les problèmes.

- Backups et Restauration

  - [ ] Planification des sauvegardes de données.
  - [ ] Procédures de restauration en cas de défaillance.


Checklist : Transformez les éléments de monitoring et de backups en une checklist pour faciliter le suivi.

## Version Beta: Lancez une version beta pour collecter les retours des utilisateurs.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 8. Documentation et Ressources

## Documentation Technique : Cette section concerne la documentation technique et la formation des utilisateurs.

  - Documentation de l'API avec Swagger/OpenAPI.
  - Documentation du code et des procédures opérationnelles.
  - Diagrammes d'architecture
    
## Ressources Externes

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

***

# 9. FAQ et Support

    Questions Fréquentes
    Contacts pour le Support

## Formation des Utilisateurs

  Guides d'utilisation pour les utilisateurs finaux.
  Screenshot, carrousel tour tuto

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>