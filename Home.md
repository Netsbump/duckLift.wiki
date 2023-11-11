<a name="wiki-top"></a>

Bienvenue sur le Wiki de DuckLift

Comment Utiliser ce Wiki : Instructions sur la navigation dans le wiki et la recherche d'informations spécifiques.

Introduction : DuckLift est une application mobile conçue pour simplifier et améliorer la visualisation et le suivi des programmes d'haltérophilie pour les membres de mon club. Cette application permet aux athlètes de consulter facilement leurs programmes, leurs progressions et de recevoir des annonces du coach directement sur leur téléphone.

L'application vise également à enrichir ma maîtrise de certaines technologies en consolidant mes compétences existantes et en en explorant de nouvelles.

## 1. Vue d'Ensemble du Projet

### Objectif du Projet
Décrivez clairement ce que votre application doit faire.

### Contraintes Techniques
Déterminez les plateformes (iOS, Android), les technologies et les outils que vous utiliserez.

### Public Cible 
Interaction avec les utilisateurs finaux pour comprendre leurs besoins.

### Fonctionnalités Clés : 
    
- Visualisation de la programmation d’haltéro publié 3 fois par semaine sur messenger par le coach
- Gestion des Athlètes : Profils détaillés, suivi des performances, planification des entraînements.
- Journal d'Entraînement : Enregistrement des exercices, des poids, et des répétitions.
- Tableau de Bord du Coach : Vue d'ensemble des performances et des progrès des athlètes.
- Notifications et Annonces : Système de notifications pour les mises à jour importantes.
- Calculateur de Charges : Outil pour calculer les charges optimales basées sur les pourcentages des maxima.
- Suivi de la Progression : Graphiques et visualisations pour suivre les progrès au fil du temps.
- Page de saisie et de visualisation des max pour calcul auto par rapport à la prog donnée
- Page messages annonce importance coach (feed)
- Page profil
- Système de notifications (nouveau message, nouvelle prog)
- Calcul auto pour les montées en charge (ex 80 → 95%)

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 2. Planification et Roadmap

### Cahier des Charges 

## Contenu Détaillé 
Fournissez des sous-sections pour le cahier des charges et la roadmap avec des détails spécifiques, comme des timelines ou des objectifs par étape.

## Roadmap et Milestones
- **Découpage en Tâches**: Divisez le projet en tâches plus petites et gérables.
- **Création de Tickets**: Utilisez des outils comme Jira ou Trello pour créer des tickets pour chaque tâche.
- **Priorisation**: Déterminez l'ordre dans lequel les tâches doivent être réalisées.
- Création de user stories et élaboration d'un backlog produit.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 3. Conception Technique

## Architecture du Système 
Définition de l'architecture système (client-serveur, microservices).

## Modélisation des Données 
Conception préliminaire de la base de données et des modèles de données.

## Conception des Classes : Définition des classes d'entités et application des principes SOLID pour une POO robuste.
Schémas et Liens : Ajout des schémas d'architecture et des modèles de données, si disponibles. liens vers des ressources externes ou des documents complémentaires.

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 4. Interface Utilisateur et UX

## Wireframes et Maquettes 
Développement de wireframes, de maquette et/ou de prototypes pour les interfaces utilisateur.

## Principes de Design UI/UX 
Inspiration, attentes, accessibilité, Lien Figma
- **Wireframes**: Créez des esquisses simples pour chaque écran de votre application.
- **Maquettes Détaillées**: Utilisez des outils comme Figma ou Adobe XD pour des maquettes plus élaborées.
- **Parcours Utilisateur**: Imaginez le chemin que l'utilisateur prendra dans l'application.
Exemples Visuels : Inclure des images de wireframes ou de maquettes. Ajoutez un lien vers Figma ou d'autres outils utilisés pour la conception.
- UI UX  ⇒  app gowod
- Penser à la visualisation tablette

<p align="right">(<a href="#wiki-top">retour en haut</a>)</p>

## 5. Développement

Environnement de Développement : VsCode, Visual Studio 2022

### Guidelines de Codage 
Fournissez des détails sur les standards de codage et les meilleures pratiques adoptées.

### Intégration des Technologies 
- Front-End : React Native, TypeScript, Expo, Chakra UI, TanStack Query, pandaCSS, React Paper (ou MUI), Storybooks, Zustand (state) et Immer, Library Mouse Events, Touch Event : https://use-gesture.netlify.app/ 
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

### Stratégie de Test
Élaborez sur les types de tests effectués et comment ils sont intégrés dans le processus de développement.

### Outils de Test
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


Checklist : Transformez les éléments de monitoring et de backups en une checklist pour faciliter le suivi.

### Version Beta: Lancez une version beta pour collecter les retours des utilisateurs.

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
