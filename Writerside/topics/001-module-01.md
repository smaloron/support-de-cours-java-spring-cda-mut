# Module 1 : Comprendre l’architecture globale et l'écosystème

Bienvenue dans ce premier module ! Avant de plonger dans le code, il est essentiel de prendre de la hauteur et de regarder la carte du monde que nous allons explorer. Construire une application, c'est comme construire une maison : on ne commence pas par poser une brique au hasard. On commence par le plan d'architecte. Ce module est notre plan.

Nous allons découvrir ensemble comment les différentes pièces du puzzle – le back-end, le front-end, la base de données – s'assemblent pour former une application web moderne, robuste et performante. Comprendre cette "vue d'ensemble" est ce qui distingue un bon développeur d'un excellent architecte logiciel.

À la fin de ce module, vous aurez une vision claire de notre objectif final et vous comprendrez le "pourquoi" derrière chaque choix technologique que nous ferons. Prêts à dessiner les plans de notre projet ? C'est parti !

## Objectifs Pédagogiques

À l'issue de ce module, vous serez capable de :

*   **Expliquer** le rôle de chaque technologie (Spring Boot, Angular, MongoDB) dans une application full-stack.
*   **Décrire** les principes fondamentaux d'une API RESTful (ressources, verbes HTTP, statelessness).
*   **Justifier** l'intérêt d'une architecture en couches (Présentation, Service, Persistance).
*   **Concevoir** l'architecture initiale et les endpoints de notre projet fil rouge, le "Gestionnaire de Tâches".

## Notions Abordées et Compétences REAC

Ce module couvre les notions fondamentales qui sont le socle de la conception d'applications.

*   **Présentation de la stack technique :** Introduction aux rôles du back-end, du front-end et de la base de données.
*   **Principes de l'API REST :** Le standard de communication pour les applications web modernes.
*   **Architecture en couches :** Une méthode éprouvée pour organiser le code de manière logique et maintenable.

Ces notions sont directement liées aux compétences suivantes du **Référentiel d'Emplois, d'Activités et de Compétences (REAC)** du titre CDA :

*   **CCP 1 - Concevoir et développer les composants d'interface utilisateur :** Comprendre comment l'interface (front-end) communique avec le back-end via l'API REST est un prérequis.
*   **CCP 2 - Concevoir et développer la persistance des données :** Savoir où se situe la couche de persistance et comment elle interagit avec le reste de l'application.
*   **CCP 3 - Concevoir et développer une application multicouche répartie :** Ce module pose les fondations théoriques de cette compétence principale.

---

## 1. La Stack Technique : Les Trois Piliers de notre Application

### Une analogie pour commencer : Le restaurant

Imaginez que vous allez au restaurant. Votre expérience se décompose en trois grands domaines :

1.  **La Salle de Restaurant (le Front-end) :** C'est l'endroit où vous vous asseyez, lisez le menu, et interagissez avec le serveur. C'est la partie visible, celle avec laquelle vous avez un contact direct. Dans notre monde, c'est l'interface utilisateur, souvent une application web ou mobile (ici, **Angular**).
2.  **La Cuisine (le Back-end) :** C'est le cœur de l'opération, invisible pour vous. C'est là que les commandes sont traitées, que les plats sont préparés selon des recettes précises. C'est la logique de l'application, les règles métier (ici, **Java/Spring Boot**).
3.  **Le Garde-manger (la Base de Données) :** C'est là que tous les ingrédients sont stockés de manière organisée. La cuisine y accède pour prendre ce dont elle a besoin. C'est là que les données de l'application sont conservées (ici, **MongoDB**).

Et comment la salle communique-t-elle avec la cuisine ? Grâce au **serveur**, qui prend votre commande sur un bon de commande standardisé et l'apporte en cuisine. Ce serveur, c'est notre **API REST**.

### Les rôles dans notre projet

*   **Back-end (Spring Boot) :** C'est le cerveau de notre "Gestionnaire de Tâches". Il sera responsable de :
    *   Gérer la logique métier (ex: une tâche ne peut pas avoir une date de fin antérieure à sa date de début).
    *   Valider les données envoyées par l'utilisateur.
    *   Sécuriser l'accès aux données (seul l'utilisateur propriétaire d'une tâche peut la modifier).
    *   Communiquer avec la base de données pour sauvegarder ou récupérer les tâches.

*   **Front-end (Angular) :** C'est l'interface graphique que l'utilisateur verra dans son navigateur. Il permettra de :
    *   Afficher la liste des tâches.
    *   Créer de nouvelles tâches via un formulaire.
    *   Modifier ou supprimer des tâches existantes.
    *   Il ne contiendra aucune logique métier complexe ; son rôle est d'afficher les données et de collecter les entrées de l'utilisateur pour les envoyer au back-end.

*   **Base de Données (MongoDB) :** C'est le système de stockage.
    *   **NoSQL / Orientée Document :** Contrairement aux bases de données relationnelles (comme MySQL), MongoDB stocke les données dans des "documents" (au format BSON, très proche du JSON). C'est très flexible et correspond bien à la manière dont on manipule les objets en programmation.

Voici une vue schématique de leur interaction :

```plantuml
@startuml
!theme plain
skinparam rectangle {
    shadowing false
    borderRadius 10
}
skinparam component {
    arrowColor #333
    borderColor #333
}

component "Client (Navigateur)" as client {
    component "Front-end (Angular)" as front
}

component "Serveur" as server {
    component "API REST (Spring Boot)" as api
}

database "Base de Données" as db {
    component "MongoDB" as mongo
}

client -right-> server : Requêtes HTTP (JSON)
server -left-> client : Réponses HTTP (JSON)
server -right-> db : Lecture / Écriture
db -left-> server : Données (BSON)

@enduml
```

---

## 2. Les APIs REST : Le Langage Commun du Web

Avez-vous déjà commandé un café ? Vous ne décrivez pas au barista le processus chimique d'infusion. Vous utilisez un langage simple et standardisé : "Un expresso, s'il vous plaît". Le barista comprend, prépare le café et vous le donne.

Une API REST (REpresentational State Transfer) fonctionne sur le même principe. C'est un ensemble de règles et de conventions pour que des systèmes informatiques (comme notre front-end et notre back-end) puissent communiquer de manière simple et standardisée via le protocole HTTP.

### Les concepts clés d'une API REST

#### a. Les Ressources

Une ressource est la chose, l'objet que l'on veut manipuler. Dans notre projet, les ressources principales seront les `Tâches` (`Task`) et les `Utilisateurs` (`User`).
Chaque ressource est identifiée par une URL unique, appelée **URI** (Uniform Resource Identifier).
*   `/api/tasks` : représente la collection de toutes les tâches.
*   `/api/tasks/123-abc-456` : représente une tâche spécifique.

#### b. Les Verbes HTTP

Les verbes HTTP définissent l'action que l'on veut effectuer sur la ressource. Les principaux sont :

| Verbe HTTP | Opération CRUD  | Description d'Exemple                                       |
|------------|-----------------|-------------------------------------------------------------|
| **GET**    | **Read**        | `GET /api/tasks` : "Donne-moi la liste de toutes les tâches." |
| **POST**   | **Create**      | `POST /api/tasks` : "Crée une nouvelle tâche avec ces infos." |
| **PUT**    | **Update**      | `PUT /api/tasks/123` : "Remplace entièrement la tâche 123."    |
| **DELETE** | **Delete**      | `DELETE /api/tasks/123` : "Supprime la tâche 123."            |
| **PATCH**  | **Update** (partiel) | `PATCH /api/tasks/123` : "Modifie juste le titre de la tâche 123." |

#### c. Le principe "Stateless" (sans état)

C'est un concept fondamental ! Le serveur ne garde **aucun souvenir** des requêtes précédentes du client. Chaque requête doit contenir toutes les informations nécessaires pour que le serveur puisse la traiter.

**Analogie :** C'est comme parler à quelqu'un qui a une mémoire à très court terme. À chaque phrase, vous devez lui rappeler le contexte. C'est plus verbeux, mais beaucoup plus simple à gérer pour le serveur, qui n'a pas besoin de stocker des "sessions" pour des milliers d'utilisateurs. Cela rend l'application beaucoup plus scalable (capable de monter en charge).

#### d. Les Codes de Statut HTTP

Le serveur répond toujours avec un code qui indique si la requête a réussi ou non. C'est essentiel pour que le client (le front-end) sache comment réagir.

*   `2xx` (Succès) :
    *   `200 OK` : Tout s'est bien passé.
    *   `201 Created` : La ressource a été créée avec succès (après un POST).
*   `4xx` (Erreur client) :
    *   `400 Bad Request` : La requête est mal formée (ex: JSON invalide).
    *   `401 Unauthorized` : Vous devez être authentifié.
    *   `403 Forbidden` : Vous êtes authentifié, mais vous n'avez pas les droits.
    *   `404 Not Found` : La ressource demandée n'existe pas.
*   `5xx` (Erreur serveur) :
    *   `500 Internal Server Error` : Une erreur inattendue s'est produite côté serveur.

### Exercice 1 : Identifier les composants d'une requête REST

Pour la requête HTTP suivante, identifiez le verbe, l'URI, la ressource ciblée et l'action souhaitée.

```http
PUT /api/users/8e7b-45a1
Content-Type: application/json

{
  "email": "nouveau.email@example.com"
}
```

#### Correction exercice 1 {collapsible='true'}

*   **Verbe HTTP :** `PUT`
*   **URI :** `/api/users/8e7b-45a1`
*   **Ressource ciblée :** L'utilisateur (`User`) avec l'identifiant `8e7b-45a1`.
*   **Action souhaitée :** Mettre à jour (remplacer complètement) les informations de cet utilisateur avec les nouvelles données fournies dans le corps de la requête.

---

## 3. L'Architecture en Couches : Organiser le Chaos

Imaginez une cuisine de restaurant où tout le monde fait tout : le chef prend les commandes, va chercher les ingrédients, cuisine, et fait la vaisselle. Ce serait un chaos total ! Les professionnels organisent la cuisine en "postes" ou "stations" : le garde-manger, la section des sauces, la section des grillades, etc. Chacun a un rôle bien défini.

En développement logiciel, c'est la même chose. On ne met pas tout le code dans un seul fichier. On l'organise en **couches (layers)**. Chaque couche a une responsabilité unique. C'est le principe de **Séparation des Préoccupations (Separation of Concerns)**.

Notre application Spring Boot suivra une architecture classique en 3 couches :

1.  **Couche Présentation (Controller) :**
    *   **Rôle :** Le "Maître d'hôtel". C'est le point d'entrée de l'application. Elle reçoit les requêtes HTTP, valide les données entrantes les plus basiques, et appelle la couche de service appropriée. Elle ne contient **aucune logique métier**. Son seul travail est de gérer la communication HTTP.
2.  **Couche Métier (Service) :**
    *   **Rôle :** Le "Chef de Cuisine". C'est le cerveau de l'application. Elle contient toutes les règles et la logique métier. Par exemple : "Pour marquer une tâche comme terminée, il faut vérifier que l'utilisateur a le droit de le faire". Elle orchestre les appels à la couche d'accès aux données.
3.  **Couche d'Accès aux Données (Repository) :**
    *   **Rôle :** Le "Commis de cuisine" qui gère le garde-manger. C'est la seule couche qui a le droit de communiquer directement avec la base de données. Son travail est de traduire les demandes de la couche de service en opérations sur la base de données (créer, lire, mettre à jour, supprimer des données).

Voici le diagramme de cette architecture :

```plantuml
@startuml
!theme plain
skinparam rectangle {
    shadowing false
    borderRadius 10
}
skinparam package {
    borderColor #333
}

package "Couche Présentation" as Presentation {
    rectangle "TaskController" as Controller
}

package "Couche Métier" as ServiceLayer {
    rectangle "TaskService" as Service
}

package "Couche d'Accès aux Données" as Data {
    rectangle "TaskRepository" as Repository
}

database "MongoDB" as DB

Controller -> Service : utilise
Service -> Repository : utilise
Repository -> DB : accède

@enduml
```

<br/>

**Pourquoi est-ce si important ?**

*   **Maintenabilité :** Si vous devez changer la base de données (passer de MongoDB à PostgreSQL), seule la couche Repository sera impactée.
*   **Testabilité :** Chaque couche peut être testée indépendamment. On peut tester la logique métier (Service) sans avoir besoin d'un vrai serveur web ou d'une vraie base de données.
*   **Clarté :** N'importe quel développeur rejoignant le projet saura immédiatement où trouver le code lié à la gestion HTTP, à la logique métier ou à la persistance.

### Exercice 2 (Exercice de Conception) : Diagramme de séquence

Dessinez le diagramme de séquence UML pour le scénario suivant : "Un utilisateur authentifié demande la création d'une nouvelle tâche via l'API".

Le diagramme doit montrer les interactions entre les composants suivants : `Client`, `TaskController`, `TaskService`, `TaskRepository`, et `Database`.

#### Correction exercice 2 {collapsible='true'}

Voici le code PlantUML pour le diagramme de séquence et le diagramme généré.

```plantuml
@startuml
title Séquence de création d'une nouvelle tâche

actor Client
participant TaskController
participant TaskService
participant TaskRepository
database Database

Client -> TaskController: POST /api/tasks\n(avec données de la tâche)
activate TaskController

TaskController -> TaskService: createTask(taskData)
activate TaskService

' Le service peut contenir de la logique métier,
' par exemple la validation des données
TaskService -> TaskService: Valider les données

TaskService -> TaskRepository: save(taskEntity)
activate TaskRepository

TaskRepository -> Database: INSERT document
activate Database
Database --> TaskRepository: document sauvegardé avec ID
deactivate Database

TaskRepository --> TaskService: taskEntity sauvegardée
deactivate TaskRepository

TaskService --> TaskController: taskEntity sauvegardée
deactivate TaskService

TaskController --> Client: 201 Created\n(avec la nouvelle tâche)
deactivate TaskController

@enduml
```

Ce diagramme illustre parfaitement le flux de contrôle à travers les couches : chaque composant ne parle qu'à son voisin direct, respectant ainsi la séparation des préoccupations.

---

## TP 1 : Conception de l'API de notre "Gestionnaire de Tâches"

Maintenant que nous avons les bases théoriques, mettons-les en pratique en concevant notre projet. Ce TP est purement théorique : pas de code, juste de la réflexion et de la conception !

### Étape 1 : Modélisation de la ressource `Task`

Définissez la structure de notre ressource principale : la Tâche (`Task`). Quels sont les champs (attributs) nécessaires pour décrire une tâche ? Pour chaque champ, précisez son nom et son type (texte, nombre, booléen, date...).

### Étape 2 : Lister les endpoints de l'API

En vous basant sur les principes REST et les verbes HTTP, listez tous les "endpoints" (les URLs) dont nous aurons besoin pour effectuer les opérations CRUD (Create, Read, Update, Delete) sur les tâches.

Pour chaque endpoint, précisez :
1.  Le Verbe HTTP
2.  L'URI
3.  Une brève description de son rôle.

### Étape 3 : Schéma d'architecture global

Dessinez un schéma d'architecture complet pour l'application "Gestionnaire de Tâches". Le schéma doit inclure :
1.  Le client (ex: navigateur web avec Angular).
2.  Le serveur back-end (Spring Boot) avec ses trois couches internes (Controller, Service, Repository).
3.  La base de données (MongoDB).
4.  Les flèches indiquant les flux de communication.

### Correction TP 1 {collapsible='true'}

#### Étape 1 : Modèle de données pour `Task`

Voici une proposition pour la structure de notre ressource `Task`.

*   **id** (String) : Identifiant unique généré par la base de données (ex: "60c72b2f9b1d8e3b3c8e4b1a").
*   **title** (String) : Le titre de la tâche (ex: "Préparer le support de cours"). Champ obligatoire.
*   **description** (String) : Une description plus détaillée de la tâche. Champ optionnel.
*   **completed** (Boolean) : Indique si la tâche est terminée ou non. Par défaut à `false`.
*   **creationDate** (DateTime) : La date et l'heure de création de la tâche.
*   **dueDate** (DateTime) : La date d'échéance de la tâche. Champ optionnel.

#### Étape 2 : Liste des Endpoints REST

| Verbe  | URI                      | Description                                                  |
|--------|--------------------------|--------------------------------------------------------------|
| `POST`   | `/api/tasks`             | Crée une nouvelle tâche. Les données sont dans le corps de la requête. |
| `GET`    | `/api/tasks`             | Récupère la liste de toutes les tâches.                      |
| `GET`    | `/api/tasks/{id}`        | Récupère une tâche spécifique par son identifiant.           |
| `PUT`    | `/api/tasks/{id}`        | Met à jour intégralement une tâche existante.                |
| `DELETE` | `/api/tasks/{id}`        | Supprime une tâche spécifique.                               |
| `GET`    | `/api/tasks?completed=true` | (Optionnel) Filtre les tâches pour ne récupérer que les terminées. |

#### Étape 3 : Schéma d'Architecture Complet

```plantuml
@startuml
!theme vibrant
title Architecture Globale - Gestionnaire de Tâches

cloud "Internet" {
    actor "Utilisateur" as user
}

rectangle "Client" as client_side {
    user -- [Navigateur Web]
    [Navigateur Web] -- [Application Angular]
}

rectangle "Serveur Back-end (notre projet)" as server_side {
    package "Spring Boot Application" {
        hexagon "API REST Endpoints" as api

        package "Couche Présentation" {
            rectangle "TaskController" as controller
        }
        package "Couche Métier" {
            rectangle "TaskService" as service
        }
        package "Couche d'Accès aux Données" {
            rectangle "TaskRepository" as repository
        }
    }
}

database "Base de Données" {
    folder "MongoDB" {
        collections "Tasks"
    }
}

[Application Angular] -right-> api : Requêtes HTTP (JSON)
api -down-> controller
controller -down-> service
service -down-> repository
repository -right-> "Tasks" : CRUD

@enduml
```

---

## Auto-évaluation

Testez vos connaissances avec ces quelques questions. Les réponses sont dans l'onglet "Corrections" pour vous permettre de réfléchir avant de regarder !

<tabs>
<tab title="Questions">

<h4>Questions ouvertes</h4>

1.  Pourquoi est-il crucial pour une API REST d'être "stateless" ? Quels sont les avantages concrets de cette approche ?
2.  Expliquez avec vos propres mots l'avantage principal de l'architecture en 3 couches (Présentation, Métier, Données).

<h4>Questions à choix multiple</h4>

3.  Quel est le rôle principal de la couche **Controller** dans une architecture en 3 couches ?

    *   a) Exécuter la logique métier complexe.
    *   b) Communiquer directement avec la base de données.
    *   c) Recevoir les requêtes HTTP, valider les entrées de base et déléguer à la couche de service.
    * 
    *   d) Gérer l'affichage de l'interface utilisateur.

4.  Quel verbe HTTP est utilisé de manière standard pour demander la création d'une nouvelle ressource ?

    *   a) GET
    *   b) PUT
    *   c) CREATE
    *   d) POST

5.  Dans notre stack technique, quelle technologie joue le rôle de la "cuisine" dans l'analogie du restaurant ?
    *   a) Angular
    *   b) MongoDB
    *   c) Spring Boot
    *   d) Le navigateur web
</tab>
<tab title="Corrections">
<h3>Réponses aux questions ouvertes</h3>
<ol>
<li>
<p>
Le fait d'être "stateless" (sans état) signifie que le serveur ne stocke aucune information sur les sessions des clients entre les requêtes. Chaque requête doit être autonome. Les avantages sont majeurs :
</p>
<ul>
<li>
<strong>Scalabilité :</strong> Il est très facile de répartir la charge sur plusieurs serveurs, car n'importe quel serveur peut traiter n'importe quelle requête. Il n'y a pas de session à synchroniser.
</li>
<li>
<strong>Robustesse :</strong> Si un serveur tombe en panne, le client peut renvoyer la même requête à un autre serveur sans problème.
</li>
<li>
<strong>Simplicité :</strong> Le serveur est plus simple à concevoir et à maintenir, car il n'a pas à gérer la complexité des états de session.
</li>
</ul>
</li>
<li>
<p>
L'avantage principal de l'architecture en 3 couches est la <strong>séparation des préoccupations (Separation of Concerns)</strong>. Chaque couche a une et une seule responsabilité. Cela rend l'application :
</p>
<ul>
<li>
<strong>Plus facile à maintenir :</strong> Un changement dans la base de données n'affecte que la couche Données.
</li>
<li>
<strong>Plus facile à tester :</strong> On peut tester la logique métier (Service) indépendamment de la base de données ou de l'API web.
</li>
<li>
<strong>Plus facile à comprendre :</strong> Le code est organisé logiquement, ce qui aide les nouveaux développeurs à s'intégrer plus rapidement.
</li>
</ul>
</li>
</ol>
<h3>Réponses aux QCM</h3>
<ol start="3">
<li>
<p>
c) Recevoir les requêtes HTTP, valider les entrées de base et déléguer à la couche de service.
</p>
</li>
<li>
<p>
d) POST
</p>
</li>
<li>
<p>
c) Spring Boot
</p>
</li>
</ol>
</tab>
</tabs>

---

## Conclusion

Bravo ! Vous avez terminé ce premier module. Nous n'avons pas encore écrit une seule ligne de code Java, mais nous avons accompli quelque chose de bien plus important : nous avons établi une fondation solide.

Vous comprenez maintenant le **plan d'ensemble** : comment un client web, une API back-end et une base de données collaborent. Vous maîtrisez le vocabulaire essentiel de l'écosystème REST et l'importance d'une architecture propre et organisée en couches. Vous avez même déjà conçu l'API de notre projet fil rouge !

Cette vision globale vous servira de boussole tout au long de ce cours. Dans le prochain module, nous allons passer de la théorie à la pratique en créant notre premier projet Spring Boot. Il est temps de mettre les mains dans le cambouis et de poser les premières briques de notre application !

## Questions Techniques pour l'Examen CDA

1.  **Qu'est-ce qu'une API RESTful ?**
    > C'est un style d'architecture logicielle pour les systèmes distribués, basé sur le protocole HTTP. Elle définit un ensemble de contraintes pour la création de services web. Les principes clés sont l'utilisation d'URI pour identifier les ressources, l'usage des verbes HTTP pour les manipuler, des représentations de ressources standardisées (comme le JSON), et la communication sans état (stateless).

2.  **Quelle est la différence entre `PUT` et `POST` ?**
    > `POST` est utilisé pour créer une nouvelle ressource. `PUT` est utilisé pour remplacer une ressource existante dans son intégralité. Une différence clé est que `PUT` est "idempotent" : appeler `PUT` plusieurs fois avec les mêmes données aura le même effet que de l'appeler une seule fois. Ce n'est pas le cas pour `POST`, qui créera une nouvelle ressource à chaque appel.

3.  **Expliquez le rôle de chaque couche dans une architecture 3-tiers (Présentation, Service, Repository).**
    > *   **Présentation (Controller) :** Gère les interactions avec le client (requêtes/réponses HTTP). C'est la porte d'entrée de l'API.
    > *   **Service (Métier) :** Contient la logique applicative et les règles métier. Elle orchestre les opérations et assure la cohérence des données.
    > *   **Repository (Accès aux Données) :** Responsable de la communication avec la source de données (base de données, fichiers...). Elle abstrait la complexité de la persistance.

4.  **Pourquoi le principe "stateless" est-il important pour la scalabilité d'une application ?**
    > Parce qu'il permet de répartir facilement les requêtes entre plusieurs instances du serveur (load balancing). Comme aucune session n'est stockée sur un serveur spécifique, n'importe quelle instance peut traiter n'importe quelle requête, ce qui permet d'ajouter ou de retirer des serveurs de manière transparente pour gérer la charge.

5.  **Citez trois codes de statut HTTP et leur signification.**
    > *   `201 Created` : Indique que la ressource a été créée avec succès, typiquement en réponse à un `POST`.
    > *   `404 Not Found` : Indique que le serveur n'a pas trouvé la ressource demandée à l'URI spécifiée.
    > *   `403 Forbidden` : Indique que le serveur a compris la requête, mais refuse de l'autoriser. L'authentification ne suffit pas, les droits d'accès sont manquants.

## Suggestions de Projets pour Pratiquer

1.  **Conception d'une API de Blog (Débutant)**
    *   **Description :** Imaginez une API pour un blog simple. Il y a des `Auteurs` et des `Articles`. Un article est écrit par un seul auteur, mais un auteur peut écrire plusieurs articles.
    *   **Piste Technique :**
        1.  Définissez les champs pour les ressources `Author` et `Post`.
        2.  Listez tous les endpoints REST nécessaires pour gérer les auteurs et les articles (CRUD pour les deux).
        3.  Dessinez le diagramme de séquence pour "Récupérer tous les articles d'un auteur spécifique".

2.  **Conception d'une API de E-commerce (Intermédiaire)**
    *   **Description :** Concevez l'API pour un site de vente en ligne. Les ressources principales sont `Customer`, `Product` et `Order`. Une commande contient plusieurs produits et appartient à un client.
    *   **Piste Technique :**
        1.  Modélisez les trois ressources et leurs relations.
        2.  Listez les endpoints. Pensez aux actions spécifiques comme "passer une commande" ou "voir l'historique des commandes d'un client".
        3.  Dessinez le schéma d'architecture global, en montrant comment les différents services (`OrderService`, `ProductService`) pourraient interagir.