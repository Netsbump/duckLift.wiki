<a name="wiki-top"></a>

Bienvenue sur le Wiki de DuckLift

Comment Utiliser ce Wiki : Instructions sur la navigation dans le wiki et la recherche d'informations spécifiques.

Introduction : DuckLift est une application mobile conçue pour simplifier et améliorer la visualisation et le suivi des programmes d'haltérophilie pour les membres de mon club. Cette application permet aux athlètes de consulter facilement leurs programmes, leurs progressions et de recevoir des annonces du coach directement sur leur téléphone.

L'application vise également à enrichir ma maîtrise de certaines technologies en consolidant mes compétences existantes et en en explorant de nouvelles.

<!-- TABLE DES MATIÈRES -->
<details>
  <summary>Table des Matières</summary>
  <ol>
    <li><a href="#vue-d-ensemble">Vue d'Ensemble du Projet</a></li>
    <li><a href="#planification-et-roadmap">Planification et Roadmap</a></li>
    <li><a href="#conception-technique">Conception Technique</a></li>
    <li><a href="#ui-ux">Interface Utilisateur et UX</a></li>
    <li><a href="#developpement">Développement</a></li>
    <li><a href="#tests">Tests et Assurance Qualité</a></li>
    <li><a href="#deploiement">Déploiement et Maintenance</a></li>
    <li><a href="#documentation">Documentation et Ressources</a></li>
    <li><a href="#faq">FAQ et Support</a></li>
    <li><a href="#journal">Journal de Bord</a></li>
  </ol>
</details>

<!-- VUE D'ENSEMBLE DU PROJET -->
<p id="vue-d-ensemble"></p>

## 1. Vue d'Ensemble du Projet

    Objectifs : 
    Public Cible : Interaction avec les utilisateurs finaux pour comprendre leurs besoins.
    Fonctionnalités Clés : Création de user stories et élaboration d'un backlog produit.
  - Gestion des Athlètes : Profils détaillés, suivi des performances, planification des entraînements.
  - Journal d'Entraînement : Enregistrement des exercices, des poids, et des répétitions.
  - Tableau de Bord du Coach : Vue d'ensemble des performances et des progrès des athlètes.
  - Notifications et Annonces : Système de notifications pour les mises à jour importantes.
  - Calculateur de Charges : Outil pour calculer les charges optimales basées sur les pourcentages des maxima.
  - Suivi de la Progression : Graphiques et visualisations pour suivre les progrès au fil du temps.


<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 2. Planification et Roadmap

    Cahier des Charges
    Roadmap et Milestones

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 3. Conception Technique

    Architecture du Système : Définition de l'architecture système (client-serveur, microservices).
    Modélisation des Données : Conception préliminaire de la base de données et des modèles de données.
    Conception des Classes : Définition des classes d'entités et application des principes SOLID pour une POO robuste.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 4. Interface Utilisateur et UX

    Wireframes et Maquettes : Développement de wireframes, de maquette et/ou de prototypes pour les interfaces utilisateur.
    Principes de Design UI/UX : Inspiration, attentes, accessibilité, Lien Figma

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 5. Développement

    Environnement de Développement : VsCode, Visual Studio 2022
    Guidelines de Codage : 
    Intégration des Technologies : 
- Front-End : React Native, TypeScript, Expo, Chakra UI, TanStack Query.
- Back-End : .NET, Entity Framework Core, LINQ, Duende Identity Server.
- Base de Données : PostgreSQL.
- CI/CD : Docker, Docker Compose, GitHub Actions (Ou Jenkins).
- Gestion de projet : Github projects
- Qualité du Code : Eslint, Prettier, SonarQube.

### Back-End .NET
  - Intégration des Design Patterns : Utilisation de modèles tels que Repository, Unit of Work, Singleton, et Factory pour structurer le code de manière efficace et maintenable.
  - API et Logique Métier : Développement de l'API (RESTful) en .NET, implémentation de la logique métier, utilisation de LINQ pour les interactions avec la base de données.
  - Authentification : Intégration de Duende Identity Server pour la gestion de l'authentification et de l'autorisation.


### Front-End React Native

  - Interface Utilisateur : Construction des vues en React Native, en utilisant des composants pour un design réactif et accessible.
  - Intégration avec le Back-End : Connexion du front-end au back-end via les API RESTful.
  - Accessibilité : RGAA 

### Sécurité

  - Sécurité : Assurer la sécurité des données utilisateur et des communications entre le client et le serveur. Définition des méthodes et outils utilisés pour sécuriser l'application dans la documentation.
  - Authentification / Autorisation : Intégration de Duende Identity Server pour l'authentification et l'autorisation.

### Performance

  - Techniques et outils utilisés pour le profiling et l'optimisation des performances.
  - Approches pour assurer des temps de réponse rapides et une utilisation efficace des ressources.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 6. Tests et Assurance Qualité

    Stratégie de Test
    Outils de Test
- Tests Unitaires :  Utilisation des frameworks comme xUnit ou NUnit (pour le Back-end) et Jest ou React Testing Library pour les composants Front-End.
  - Tests d'Intégration : Vérification de l'interaction entre différents modules et services.
  - Tests E2E : Utilisation Playwright pour simuler des scénarios utilisateur complets

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 7. Déploiement et Maintenance

### Processus de Déploiement : 
  - CI/CD : Mise en place d'un pipeline d'intégration continue et de déploiement continu avec GitHub Actions (ou Jenkins).
  - Stratégies de Déploiement : Déployer l'application sur des plateformes cloud telles que Heroku, Vercel ou Netlify.

### Environnements de Staging et Production : 

  - Définition : L'environnement de staging, ou de préproduction, est une réplique exacte de l'environnement de production. Il est utilisé pour tester      les codes, les mises à jour ou les nouvelles fonctionnalités dans des conditions presque identiques à celles de l'environnement de production.
  - Objectif : Le but principal est de valider le logiciel dans un environnement qui simule étroitement le monde réel ou la production. Cela permet de détecter et de corriger les bugs, les problèmes de performance ou tout autre problème avant que le logiciel ne soit déployé en production.
  - Tests : Les tests dans l'environnement de staging peuvent inclure des tests d'intégration, des tests de charge et de performance, et des tests d'acceptation utilisateur.

### Monitoring et Logging : 

  - [ ] Systèmes de monitoring et de logging mis en place.
  - [ ] Stratégies pour surveiller la santé de l'application et détecter rapidement les problèmes.

- Backups et Restauration

  - [ ] Planification des sauvegardes de données.
  - [ ] Procédures de restauration en cas de défaillance.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 8. Documentation et Ressources

### Documentation Technique : Cette section concerne la documentation technique et la formation des utilisateurs.

  - Documentation de l'API avec Swagger/OpenAPI.
  - Documentation du code et des procédures opérationnelles.
  - Diagrammes d'architecture
    
### Ressources Externes

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 9. FAQ et Support

    Questions Fréquentes
    Contacts pour le Support

### Formation des Utilisateurs

  Guides d'utilisation pour les utilisateurs finaux.
  Screenshot, carrousel tour tuto

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 10. Journal de Bord

    Mises à Jour du Projet
    Réflexions et Apprentissages

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>
