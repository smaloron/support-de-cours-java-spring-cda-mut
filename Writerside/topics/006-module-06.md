# Module 6 : Intégration de MongoDB avec Spring Data

Félicitations pour être arrivé jusqu'ici ! Nous avons construit une application impressionnante : elle est bien
structurée, robuste, sécurisée... mais elle a un petit défaut : elle est amnésique. Chaque fois que nous la redémarrons,
toutes nos tâches et nos utilisateurs disparaissent. Notre "garde-manger", qui était jusqu'à présent une simple `Map` en
mémoire, est vidé à chaque coupure de courant.

Il est temps de connecter notre application à un véritable cerveau externe, une base de données persistante qui se
souviendra de tout. Nous avons choisi **MongoDB**, une base de données NoSQL très populaire, flexible et performante,
particulièrement bien adaptée aux applications modernes.

Et la bonne nouvelle ? Grâce à la magie de **Spring Data**, le processus est beaucoup plus simple que vous ne
l'imaginez. Spring Data est une couche d'abstraction qui simplifie radicalement l'accès aux données.

**Analogie :** Imaginez que vous deviez commander des ingrédients dans une langue étrangère très complexe (le langage de
requête de la base de données). Ce serait fastidieux et source d'erreurs. Spring Data agit comme un traducteur
universel. Vous lui parlez dans un langage simple et familier (des méthodes Java comme `findById` ou `save`), et il se
charge de traduire vos demandes dans la langue spécifique du garde-manger (MongoDB), et de vous ramener les ingrédients
parfaitement préparés.

Dans ce module, nous allons brancher notre application à MongoDB, remplacer notre `InMemoryRepository` par un vrai
`MongoRepository`, et voir notre application devenir enfin complète et persistante.

## Objectifs Pédagogiques

À l'issue de ce module, vous serez capable de :

* **Connecter** une application Spring Boot à une base de données MongoDB locale (via Docker).
* **Utiliser** les annotations de Spring Data MongoDB pour mapper vos objets Java à des documents MongoDB.
* **Remplacer** une persistance en mémoire par une solution réelle sans modifier les couches Service ou Controller.
* **Implémenter** des requêtes personnalisées simples en utilisant les "query methods" de Spring Data.

## Notions Abordées et Compétences REAC

Ce module finalise notre application en la dotant d'une persistance réelle.

* **MongoDB & NoSQL :** Concepts de base (documents, collections).
* **Docker & Docker Compose :** Lancer et orchestrer une base de données en conteneur.
* **Spring Data MongoDB :** Dépendance `spring-boot-starter-data-mongodb`.
* **Mapping Objet-Document :** Annotations `@Document`, `@Id`.
* **`MongoRepository` :** L'interface magique qui fournit les opérations CRUD.
* **Query Methods :** Déclarer des requêtes en nommant simplement des méthodes.
* **Indexation :** Annotation `@Indexed` pour améliorer les performances de recherche.

Ce module est le cœur de la compétence suivante du REAC :

* **CCP 2 - Concevoir et développer la persistance des données :** Ce module est une mise en pratique complète de cette
  compétence, allant de la connexion à la base de données jusqu'à l'implémentation des opérations de persistance pour
  les entités de l'application.

---

## 1. Comprendre MongoDB : les concepts fondamentaux

Avant de plonger dans le code, prenons le temps de bien comprendre ce qu'est MongoDB et comment elle fonctionne.

### 1.1. SQL vs NoSQL : deux philosophies différentes

Vous connaissez peut-être déjà les bases de données relationnelles (SQL) comme MySQL ou PostgreSQL. Ces bases structurent les données dans des **tables** avec des **colonnes** rigides et des **lignes** uniformes. Chaque ligne a exactement les mêmes colonnes.

MongoDB adopte une approche radicalement différente. C'est une base de données **orientée document** :

| Concept SQL          | Équivalent MongoDB    | Description                                                  |
|----------------------|-----------------------|--------------------------------------------------------------|
| Base de données      | Base de données       | Conteneur principal (ex: `doitnow`)                          |
| Table                | **Collection**        | Regroupement de données similaires (ex: `tasks`, `users`)    |
| Ligne (row)          | **Document**          | Un enregistrement individuel (format JSON/BSON)              |
| Colonne              | **Champ (field)**     | Une propriété du document                                    |
| Schéma fixe          | **Schéma flexible**   | Chaque document peut avoir une structure différente           |
| JOIN entre tables    | **Documents imbriqués** | Les données liées sont souvent embarquées dans le document |

**Analogie :** Pensez à une base SQL comme un classeur avec des feuilles de calcul très rigides — chaque ligne a exactement les mêmes colonnes. MongoDB, c'est plutôt un classeur de fiches Bristol : chaque fiche peut contenir des informations différentes, et vous pouvez même coller des post-its supplémentaires (documents imbriqués) sur certaines fiches.

### 1.2. Le format des documents MongoDB

Un document MongoDB est essentiellement un objet **JSON** (techniquement stocké en BSON — Binary JSON, pour de meilleures performances). Voici à quoi ressemblera un document de notre collection `tasks` :

```json
{
  "_id": "664f1a2b3c4d5e6f7a8b9c0d",
  "title": "Apprendre Spring Data",
  "description": "Intégrer MongoDB dans mon application Spring Boot",
  "completed": false,
  "_class": "com.example.doitnow.model.Task"
}
```

Points importants à noter :
- **`_id`** : MongoDB génère automatiquement un identifiant unique (ObjectId) si vous n'en fournissez pas. Spring Data se charge de mapper notre champ `id` Java vers ce `_id` MongoDB.
- **`_class`** : Spring Data ajoute automatiquement ce champ pour savoir quelle classe Java correspond à ce document. C'est transparent pour nous.
- **Pas de schéma imposé** : Rien n'empêche un document d'avoir des champs supplémentaires par rapport à un autre dans la même collection. C'est la flexibilité du NoSQL.

### 1.3. Quand choisir MongoDB ?

MongoDB est particulièrement adapté quand :
- Vos données ont une **structure variable** (ex: des produits avec des attributs différents selon la catégorie).
- Vous avez besoin de **scalabilité horizontale** (ajouter des serveurs plutôt que d'augmenter la puissance d'un seul).
- Vos données sont naturellement **hiérarchiques** (ex: un article de blog avec ses commentaires imbriqués).
- Vous voulez un **développement rapide** avec un schéma qui évolue facilement.

---

## 2. Lancement de MongoDB avec Docker

Avant de pouvoir nous connecter à MongoDB, il nous faut une instance qui tourne. La manière la plus simple et la plus
propre de le faire en développement est d'utiliser **Docker**. Docker permet de lancer des applications dans des
conteneurs isolés, sans avoir à installer tout un tas de logiciels directement sur votre machine.

**Analogie :** C'est comme avoir une "cuisine de location" parfaitement équipée pour MongoDB. Vous pouvez l'utiliser
quand vous en avez besoin et la "rendre" (arrêter le conteneur) sans qu'elle n'ait laissé la moindre trace sur votre
système.

### 2.1. Méthode rapide : `docker run`

<procedure title="Lancer MongoDB avec Docker">
    <step>
        <b>Installer Docker Desktop</b>
        <p>
        Si ce n'est pas déjà fait, téléchargez et installez <a href="https://www.docker.com/products/docker-desktop/">Docker Desktop</a> pour votre système d'exploitation.
        </p>
    </step>
    <step>
        <b>Lancer le conteneur MongoDB</b>
        <p>
        Ouvrez un terminal et exécutez la commande suivante :
        </p>

```bash
docker run -d --name mongo-db -p 27017:27017 mongo
```

<b>Explication de la commande :</b>
<ul>
    <li><code>docker run</code> : Lance un conteneur.</li>
    <li><code>-d</code> : Mode "detached", le conteneur tourne en arrière-plan.</li>
    <li><code>--name mongo-db</code> : Donne un nom facile à retenir à notre conteneur.</li>
    <li><code>-p 27017:27017</code> : Mappe le port 27017 du conteneur au port 27017 de votre machine. C'est le port par défaut de MongoDB.</li>
    <li><code>mongo</code> : Le nom de l'image Docker officielle de MongoDB à utiliser. Docker la téléchargera si vous ne l'avez pas.</li>
</ul>
</step>
<step>
    <b>Vérifier que le conteneur tourne</b>
    <p>
    Exécutez la commande <code>docker ps</code>. Vous devriez voir votre conteneur <code>mongo-db</code> dans la liste avec le statut "Up".
    </p>
</step>
<step>
        <b>(Optionnel) Installer un client graphique</b>
        <p>
        Pour visualiser les données, installez <a href="https://www.mongodb.com/try/download/compass">MongoDB Compass</a>. C'est un outil très pratique. Vous pourrez vous connecter à votre base de données locale en utilisant l'adresse par défaut <code>mongodb://localhost:27017</code>.
        </p>
    </step>

</procedure>

### 2.2. Méthode recommandée : Docker Compose

La commande `docker run` fonctionne bien, mais elle a un inconvénient : si vous supprimez votre conteneur, **vous perdez toutes vos données**. De plus, la commande est longue et difficile à mémoriser.

**Docker Compose** résout ces problèmes. C'est un outil qui permet de décrire toute votre infrastructure (bases de données, services, réseaux...) dans un **fichier YAML** versionné avec votre code. Ainsi, n'importe quel développeur de l'équipe peut lancer tout l'environnement en une seule commande.

**Analogie :** Si `docker run` c'est donner des instructions orales à un cuisinier, Docker Compose c'est écrire la recette complète dans un livre. Tout le monde peut la reproduire à l'identique.

#### Créer le fichier `docker-compose.yml`

Créez un fichier `docker-compose.yml` **à la racine de votre projet** (au même niveau que le `pom.xml`) :

```yaml
services:

  mongodb:
    image: mongo:7           # Image officielle MongoDB version 7
    container_name: mongo-db
    ports:
      - "27017:27017"        # Port exposé sur votre machine
    volumes:
      - mongo-data:/data/db  # Volume nommé pour persister les données
    environment:
      MONGO_INITDB_DATABASE: doitnow  # Base de données créée au démarrage
    restart: unless-stopped  # Redémarre automatiquement sauf arrêt manuel

  mongo-express:
    image: mongo-express:latest   # Interface web d'administration
    container_name: mongo-express
    ports:
      - "8082:8081"               # Accessible sur http://localhost:8082
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://mongodb:27017/
      ME_CONFIG_BASICAUTH: "false"   # Pas d'authentification (dev uniquement !)
    depends_on:
      - mongodb                   # Attend que MongoDB soit démarré
    restart: unless-stopped

volumes:
  mongo-data:   # Déclaration du volume nommé — les données survivent aux redémarrages
```

> ⚠️ **Note importante sur les ports :** Notre application Spring Boot tourne sur le port `8081` (défini dans `application.properties`). Mongo Express tourne aussi par défaut sur le port `8081` à l'intérieur de son conteneur. Pour éviter un conflit, nous mappons Mongo Express sur le port **`8082`** de notre machine (`"8082:8081"`). Vous accéderez à Mongo Express via `http://localhost:8082`.

#### Explication détaillée du fichier

**Le service `mongodb` :**
- **`image: mongo:7`** : Utilise la version 7 de MongoDB. Fixer la version évite les surprises lors des mises à jour.
- **`volumes: mongo-data:/data/db`** : C'est le point crucial. Un **volume Docker** est un espace de stockage géré par Docker qui persiste même si le conteneur est supprimé et recréé. `/data/db` est le répertoire où MongoDB stocke ses données à l'intérieur du conteneur.
- **`environment`** : Les variables d'environnement permettent de configurer le conteneur. `MONGO_INITDB_DATABASE` demande à MongoDB de créer la base `doitnow` au premier lancement.
- **`restart: unless-stopped`** : Le conteneur redémarrera automatiquement (par exemple après un redémarrage de votre machine), sauf si vous l'arrêtez explicitement.

**Le service `mongo-express` (optionnel mais très pratique) :**
- C'est une **interface web** légère pour visualiser et gérer votre base MongoDB, accessible sur `http://localhost:8082`.
- **`depends_on`** : Garantit que MongoDB est lancé avant Mongo Express.
- C'est une alternative à MongoDB Compass qui ne nécessite aucune installation.

> ⚠️ **Attention** : Cette configuration est destinée au **développement local uniquement**. En production, il faudrait ajouter une authentification, des réplica sets, et des paramètres de sécurité.

#### Commandes Docker Compose essentielles

```bash
# Démarrer tous les services (en arrière-plan)
docker compose up -d

# Voir les logs en temps réel
docker compose logs -f

# Voir les logs d'un service spécifique
docker compose logs -f mongodb

# Vérifier l'état des services
docker compose ps

# Arrêter tous les services (les données sont conservées dans le volume)
docker compose down

# Arrêter ET supprimer les données (⚠️ destructif !)
docker compose down -v
```

> **Bonne pratique** : Ajoutez votre `docker-compose.yml` dans votre dépôt Git. Ainsi, tout nouveau développeur sur le projet peut lancer l'infrastructure complète avec un simple `docker compose up -d`.

---

## 3. Configuration de Spring Data MongoDB

Maintenant que notre base de données est prête, connectons notre application Spring Boot.

1. **Ajouter la dépendance**
   Ajoutez le starter Spring Data MongoDB à votre `pom.xml`.

   ```xml
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-data-mongodb</artifactId>
   </dependency>
   ```

2. **Configurer la connexion**
   Ouvrez votre fichier `src/main/resources/application.properties` et ajoutez la ligne suivante :

   ```properties
   spring.data.mongodb.uri=mongodb://localhost:27017/doitnow
   ```
    * `mongodb://localhost:27017` : C'est l'adresse de notre conteneur Docker.
    * `/doitnow` : C'est le nom de la base de données que nous voulons utiliser. MongoDB la créera automatiquement à
      la première connexion si elle n'existe pas.

### Comprendre ce qui se passe "sous le capot"

Quand vous ajoutez la dépendance `spring-boot-starter-data-mongodb` et la propriété de connexion, Spring Boot fait automatiquement plusieurs choses au démarrage :

1. **Crée un `MongoClient`** : c'est l'objet qui gère la connexion réseau avec le serveur MongoDB (pool de connexions, timeouts, etc.).
2. **Crée un `MongoTemplate`** : c'est un outil de bas niveau qui permet d'exécuter des opérations MongoDB (insertions, requêtes, agrégations...). On peut l'utiliser directement pour des cas complexes.
3. **Scanne les interfaces Repository** : Spring Data détecte automatiquement vos interfaces qui étendent `MongoRepository` et génère une implémentation concrète pour chacune.
4. **Crée les index** : Au démarrage, Spring parcourt vos classes annotées `@Document` et crée les index déclarés avec `@Indexed`.

C'est tout ! Grâce à l'autoconfiguration de Spring Boot, le simple fait d'ajouter la dépendance et la chaîne de
connexion suffit pour que Spring crée et configure tout le nécessaire pour communiquer avec MongoDB.

### Configuration avancée (optionnel)

Pour les curieux, voici d'autres propriétés utiles que vous pouvez ajouter dans `application.properties` :

```properties
# Activer les logs des requêtes MongoDB (très utile en développement)
logging.level.org.springframework.data.mongodb.core.MongoTemplate=DEBUG

# Timeout de connexion (en millisecondes)
spring.data.mongodb.uri=mongodb://localhost:27017/doitnow?connectTimeoutMS=5000&socketTimeoutMS=5000
```

---

## 4. Le Modèle de Données : de `@Data` à `@Document`

Nous devons maintenant indiquer à Spring Data comment mapper notre classe Java `Task` à un "document" dans une
collection MongoDB. Pour cela, nous utilisons des annotations.

### 4.1. Comprendre le mapping Objet-Document

Le mapping Objet-Document (ODM) est le processus qui transforme un objet Java en document JSON/BSON (et inversement). Voici comment cela fonctionne concrètement :

```plantuml
@startuml

skinparam defaultTextAlignment left
skinparam rectangleFontName Monospaced

rectangle "**Objet Java**\n\nTask\n  id = "abc123"\n  title = "Courses"\n  completed = false\n  description = null" as A

rectangle "**Document MongoDB**\n\n{\n  "_id": "abc123",\n  "title": "Courses",\n  "completed": false,\n  "_class": "...model.Task"\n}" as B

A <--> B

@enduml
```

Remarquez que le champ `description` à `null` n'est **pas stocké** dans le document MongoDB. C'est l'un des avantages du modèle flexible : on ne gaspille pas d'espace pour les valeurs absentes.

### 4.2. Annoter la classe `Task`

**`Task.java` (Avant)**

```java
@Data
@Document(collection = "tasks")
public class Task {
    private String id;
    private String title;
    private String description;
    private boolean completed;
}
```

**`Task.java` (Après — avec les annotations Spring Data)**

```java
package com.example.doitnow.model;

import lombok.Data;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.data.mongodb.core.index.Indexed;

@Data
@Document(collection = "tasks") // Mappe cette classe à la collection "tasks" dans MongoDB
public class Task {

    @Id // Marque ce champ comme l'identifiant unique du document
    private String id;

    @Indexed // Crée un index sur ce champ pour accélérer les recherches
    private String title;

    private String description;

    private boolean completed;
}
```

### 4.3. Les annotations en détail

* **`@Document(collection = "tasks")`** : Indique que les objets de cette classe doivent être stockés dans la collection
  nommée `tasks`. Si vous omettez le paramètre `collection`, Spring Data utilisera le nom de la classe en minuscules (ici, `task`).

* **`@Id`** : Indique à Spring Data que ce champ est la clé primaire du document. Spring et MongoDB peuvent le générer
  automatiquement si on le laisse `null`. Le type `String` est recommandé car MongoDB utilise des `ObjectId` en interne, qui sont naturellement représentés comme des chaînes de 24 caractères hexadécimaux (ex: `"664f1a2b3c4d5e6f7a8b9c0d"`).

* **`@Indexed`** : C'est une optimisation. Cela demande à MongoDB de créer un **index** sur le champ `title`. Un index est comme
  l'index à la fin d'un livre : il permet de retrouver très rapidement les documents par leur titre sans avoir à scanner
  toute la collection.

> 💡 **Qu'est-ce qu'un index ?** Sans index, pour trouver une tâche par son titre, MongoDB devrait lire **chaque document** de la collection (c'est un "full collection scan"). Avec un index, MongoDB maintient une structure de données triée (un arbre B) qui lui permet de sauter directement aux documents correspondants. Sur une collection de 1 million de documents, cela peut faire la différence entre une requête de 500ms et une requête de 2ms.

### 4.4. Exercice 1 : Mapper l'entité `User`

Faites la même chose pour votre classe `User`. Annotez-la pour qu'elle soit mappée à une collection "users" et
assurez-vous que le champ `email` est unique et indexé pour des recherches rapides.

> **Rappel :** Notre classe `User` utilise déjà les annotations Lombok `@Builder`, `@AllArgsConstructor` et `@NoArgsConstructor` en plus de `@Data`. Ces annotations sont nécessaires car notre `AuthenticationService` utilise le pattern Builder (`User.builder().email(...).build()`) pour créer les utilisateurs. Conservez-les.

#### Correction exercice 1 {collapsible='true'}

```java
package com.example.doitnow.model;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.List;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "users")
public class User implements UserDetails {

    @Id
    private String id;

    // L'email doit être unique, et on veut pouvoir chercher rapidement par email
    @Indexed(unique = true)
    private String email;

    private String password;

    // --- Implémentation des méthodes UserDetails ---

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of();
    }

    @Override
    public String getUsername() {
        return email;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }
}
```

L'option `unique = true` sur `@Indexed` ajoute une contrainte au niveau de la base de données, empêchant l'insertion de
deux utilisateurs avec le même email. Si vous tentez d'insérer un doublon, MongoDB lèvera une exception `DuplicateKeyException` que vous pourrez intercepter dans votre couche Service.

> **Pourquoi `@Builder` + `@NoArgsConstructor` + `@AllArgsConstructor` ?** Le pattern Builder de Lombok (`@Builder`) a besoin d'un constructeur avec tous les arguments pour fonctionner. Or, Spring Data MongoDB a besoin d'un constructeur sans arguments (`@NoArgsConstructor`) pour instancier les objets quand il lit un document. On met donc les trois annotations ensemble pour satisfaire les deux besoins. Sans `@NoArgsConstructor`, Spring Data ne pourrait pas créer d'instance de `User` en lisant la base de données.

---

## 5. Repositories Spring Data : La Fin du Code Répétitif

C'est ici que la magie opère. Rappelez-vous notre interface `TaskRepository` et notre implémentation
`InMemoryTaskRepository` ? Nous allons pouvoir supprimer cette dernière !

Avec Spring Data, il suffit de créer une interface qui étend `MongoRepository`. Spring va **automatiquement générer une
implémentation complète** pour nous au démarrage de l'application.

### 5.1. Ce que `MongoRepository` vous offre gratuitement

En étendant `MongoRepository<Task, String>`, vous héritez d'un arsenal complet de méthodes sans écrire une seule ligne d'implémentation :

| Méthode                       | Description                                          |
|-------------------------------|------------------------------------------------------|
| `save(entity)`                | Insère ou met à jour un document                     |
| `findById(id)`                | Retrouve un document par son `_id`                   |
| `findAll()`                   | Récupère tous les documents de la collection         |
| `deleteById(id)`              | Supprime un document par son `_id`                   |
| `count()`                     | Compte le nombre total de documents                  |
| `existsById(id)`              | Vérifie si un document existe                        |
| `findAll(Sort)`               | Récupère tous les documents triés                    |
| `findAll(Pageable)`           | Récupère les documents avec pagination               |
| `saveAll(entities)`           | Insère/met à jour plusieurs documents en une fois    |
| `deleteAll()`                 | Supprime tous les documents de la collection         |

**Analogie :** C'est comme si quelqu'un avait déjà écrit tout le code CRUD pour vous. Vous n'avez qu'à dire "je veux un repository pour les tâches" et Spring vous livre un service complet, clé en main.

### 5.2. Le nouveau `TaskRepository`

**`TaskRepository.java` (Après)**

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Task;
import org.springframework.data.mongodb.repository.MongoRepository;

import java.util.List;

public interface TaskRepository extends MongoRepository<Task, String> {

    // Une requête personnalisée !
    List<Task> findByCompleted(boolean completed);

    // Une autre !
    List<Task> findByTitleContainingIgnoreCase(String keyword);
}
```

**Explication :**

* `extends MongoRepository<Task, String>` : On dit à Spring Data "Je veux un repository pour gérer des entités de type
  `Task`, dont la clé primaire est de type `String`".
* En faisant cela, nous héritons **gratuitement** de toutes ces méthodes : `save()`, `findAll()`, `findById()`,
  `deleteById()`, `count()`, et bien d'autres ! Plus besoin de les écrire nous-mêmes.

### 5.3. Query Methods : Des Requêtes sans Écrire de Requêtes

Regardez la méthode `findByCompleted(boolean completed)`. C'est une "query method". En respectant une convention de
nommage précise (`findBy<NomDuChamp>`), Spring Data est capable de comprendre la méthode et de générer la requête
MongoDB correspondante automatiquement.

* `findByCompleted(...)` → Cherche les tâches où le champ `completed` correspond à la valeur passée.
* `findByTitleContainingIgnoreCase(...)` → Cherche les tâches où le champ `title` contient le mot-clé, sans tenir
  compte de la casse.

#### Les mots-clés des Query Methods

Voici les mots-clés les plus courants que vous pouvez combiner dans vos noms de méthodes :

| Mot-clé                    | Exemple                                     | Requête générée                          |
|----------------------------|---------------------------------------------|------------------------------------------|
| `findBy`                   | `findByTitle(String title)`                 | Égalité exacte sur `title`               |
| `Containing`               | `findByTitleContaining(String keyword)`      | Contient le texte (LIKE %keyword%)       |
| `IgnoreCase`               | `findByTitleIgnoreCase(String title)`        | Recherche insensible à la casse          |
| `Between`                  | `findByCreatedAtBetween(Date d1, Date d2)`  | Entre deux valeurs                       |
| `LessThan` / `GreaterThan` | `findByAgeLessThan(int age)`               | Comparaison numérique                    |
| `OrderBy`                  | `findByCompletedOrderByTitleAsc(boolean c)` | Résultats triés par titre ascendant      |
| `And` / `Or`               | `findByTitleAndCompleted(String t, boolean c)` | Combinaison de critères               |
| `IsNull` / `IsNotNull`     | `findByDescriptionIsNotNull()`              | Vérifie la présence d'un champ           |
| `True` / `False`           | `findByCompletedTrue()`                     | Raccourci pour les booléens              |
| `existsBy`                 | `existsByEmail(String email)`               | Retourne `true`/`false` au lieu d'un objet |

C'est extrêmement puissant et lisible. Spring Data analyse le nom de la méthode, en extrait les champs et les opérateurs, et construit la requête MongoDB correspondante à la volée.

> **Astuce** : Si votre IDE (IntelliJ IDEA) connaît Spring Data, il vous proposera l'autocomplétion pour les noms de champs dans les query methods !

---

## TP 6 : Migration vers une Persistance MongoDB

L'objectif final : remplacer complètement notre système en mémoire par MongoDB.

### Étape 1 : Prérequis

1. Lancez une instance MongoDB avec Docker Compose (créez le fichier `docker-compose.yml` et lancez `docker compose up -d`).
2. Ajoutez la dépendance `spring-boot-starter-data-mongodb` au `pom.xml`.
3. Configurez l'URI de connexion dans `application.properties`.

### Étape 2 : Mettre à jour les Entités

1. Annotez vos classes `Task` et `User` avec `@Document` et `@Id`.
2. Ajoutez des index (`@Indexed`) pertinents (ex: `title` sur `Task`, `email` (unique) sur `User`).

### Étape 3 : Créer les Repositories Spring Data

1. Supprimez les classes `InMemoryTaskRepository` et `InMemoryUserRepository`.
2. Modifiez vos interfaces `TaskRepository` et `UserRepository` pour qu'elles étendent `MongoRepository`.
    * `TaskRepository extends MongoRepository<Task, String>`
    * `UserRepository extends MongoRepository<User, String>`
3. Dans `UserRepository`, la méthode `findByEmail` que nous utilisions pour la sécurité devient une query method.
   Changez sa signature pour `Optional<User> findByEmail(String email);`.
4. Ajoutez aussi `boolean existsByEmail(String email);` dans `UserRepository` — c'est une query method que notre `AuthenticationService` utilise pour vérifier les doublons d'email avant l'inscription.

### Étape 4 : Adapter le code et tester

1. Relancez votre application. Si tout est bien configuré, elle devrait démarrer sans erreur. Les couches `Service` et
   `Controller` ne devraient nécessiter **aucune modification**, car elles dépendaient des interfaces Repository, pas
   des implémentations. C'est toute la puissance de la programmation orientée interface !
2. Utilisez Postman, Insomnia, ou les fichiers `.http` fournis pour tester tout le cycle de vie :
    1. Inscrivez un nouvel utilisateur via `POST /api/auth/register`. Vérifiez dans MongoDB Compass (ou Mongo Express sur `http://localhost:8082`) qu'un document a été créé dans la collection `users`.
    2. Connectez-vous avec cet utilisateur via `POST /api/auth/login` pour obtenir un token JWT.
    3. Créez plusieurs tâches avec ce token. Vérifiez leur création dans la collection `tasks`.
    4. Arrêtez complètement votre application Spring Boot, puis relancez-la.
    5. Essayez de récupérer la liste des tâches (avec le token). Les tâches devraient toujours être là ! La persistance
       fonctionne.

### Étape 5 (Bonus) : Ajouter un endpoint de recherche

1. Ajoutez une query method dans `TaskRepository`, par exemple `List<Task> findByCompleted(boolean completed);`.
2. Ajoutez une méthode dans `TaskService` pour appeler ce nouveau repository.
3. Ajoutez un nouvel endpoint dans `TaskController`, par exemple `GET /api/tasks/search?completed=true`, qui utilise ce
   service pour retourner uniquement les tâches complétées.

### Correction TP 6 {collapsible='true'}

La correction de ce TP consiste principalement en la transformation du code existant. Voici le code **complet** de chaque classe mise en œuvre, accompagné de **commentaires pédagogiques détaillés** qui expliquent non seulement *ce que fait* chaque partie, mais aussi *pourquoi* elle est écrite ainsi.

---

#### Vue d'ensemble de l'architecture

Avant de plonger dans le code, voici un diagramme de classes montrant la structure complète de l'application après la migration vers MongoDB :

```plantuml
@startuml
skinparam linetype ortho
skinparam classAttributeIconSize 0

package "model" #DDEBF7 {
  class Task {
    - id : String
    - title : String
    - description : String
    - completed : boolean
  }
  note right of Task
    @Document(collection = "tasks")
    @Id sur id
    @Indexed sur title
  end note

  class User {
    - id : String
    - email : String
    - password : String
    + getUsername() : String
    + getAuthorities() : Collection
  }
  note right of User
    @Document(collection = "users")
    @Id sur id
    @Indexed(unique=true) sur email
    Implémente UserDetails
  end note
  User ..|> UserDetails
}

package "repository" #E2EFDA {
  interface TaskRepository {
    + findByCompleted(boolean) : List<Task>
    + findByTitleContainingIgnoreCase(String) : List<Task>
  }
  interface UserRepository {
    + findByEmail(String) : Optional<User>
    + existsByEmail(String) : boolean
  }
  TaskRepository --|> MongoRepository
  UserRepository --|> MongoRepository
}

package "dto" #FFF2CC {
  class CreateTaskDTO {
    - title : String
    - description : String
  }
  class TaskDTO {
    - id : String
    - title : String
    - description : String
    - completed : boolean
  }
  class RegisterRequest {
    - email : String
    - password : String
  }
  class AuthenticationRequest {
    - email : String
    - password : String
  }
  class AuthenticationResponse {
    - token : String
  }
}

package "service" #FCE4D6 {
  class TaskService {
    - taskRepository : TaskRepository
    + getAllTasks() : List<TaskDTO>
    + getTaskById(String) : TaskDTO
    + createTask(CreateTaskDTO) : TaskDTO
    + updateTask(String, TaskDTO) : TaskDTO
    + deleteTask(String)
    + getTasksByCompleted(boolean) : List<TaskDTO>
    + searchTasksByTitle(String) : List<TaskDTO>
    - toDTO(Task) : TaskDTO
  }
  class AuthenticationService {
    - userRepository : UserRepository
    - passwordEncoder : PasswordEncoder
    - jwtService : JwtService
    - authenticationManager : AuthenticationManager
    + register(RegisterRequest) : AuthenticationResponse
    + authenticate(AuthenticationRequest) : AuthenticationResponse
  }
  class JwtService {
    + extractUsername(String) : String
    + generateToken(UserDetails) : String
    + isTokenValid(String, UserDetails) : boolean
  }
  class UserService {
    + register(User) : User
    + loadUserByUsername(String) : UserDetails
  }
}

package "controller" #E8DAEF {
  class TaskController {
    + getAllTasks() : ResponseEntity
    + getTaskById(String) : ResponseEntity
    + createTask(CreateTaskDTO) : ResponseEntity
    + updateTask(String, TaskDTO) : ResponseEntity
    + deleteTask(String) : ResponseEntity
    + searchTasks(Boolean, String) : ResponseEntity
  }
  class AuthController {
    + register(RegisterRequest) : ResponseEntity
    + login(AuthenticationRequest) : ResponseEntity
  }
}

TaskController --> TaskService
AuthController --> AuthenticationService
TaskService --> TaskRepository
AuthenticationService --> UserRepository
AuthenticationService --> JwtService

interface UserDetails
interface MongoRepository

@enduml
```

Ce diagramme montre clairement la séparation en couches :
- **`controller`** : Reçoit les requêtes HTTP et renvoie les réponses.
- **`service`** : Contient la logique métier.
- **`repository`** : Communique avec MongoDB.
- **`model`** : Les entités persistées.
- **`dto`** : Les objets de transfert entre le client et les services.

---

#### Diagramme de séquence : Création d'une tâche (POST /api/tasks)

Voici le parcours complet d'une requête de création de tâche, de l'arrivée HTTP jusqu'à la persistance en base de données :

```plantuml
@startuml
actor Client
participant "JwtAuthFilter" as Filter
participant "TaskController" as Ctrl
participant "TaskService" as Svc
participant "TaskRepository\n(MongoRepository)" as Repo
database "MongoDB" as DB

Client -> Filter : POST /api/tasks\n+ Header: Bearer <token>\n+ Body: { title, description }
Filter -> Filter : Extraire le JWT du header
Filter -> Filter : Valider le token (signature, expiration)
Filter -> Ctrl : Requête authentifiée

Ctrl -> Ctrl : @Valid vérifie CreateTaskDTO\n(title obligatoire, 3-100 car.)
Ctrl -> Svc : createTask(createTaskDTO)

Svc -> Svc : Créer un objet Task\nà partir du DTO
Svc -> Repo : save(task)
Repo -> DB : Insérer le document\ndans la collection "tasks"
DB --> Repo : Document avec _id généré
Repo --> Svc : Task (avec id)
Svc -> Svc : Convertir Task → TaskDTO\n(méthode toDTO)
Svc --> Ctrl : TaskDTO
Ctrl --> Client : 201 Created + TaskDTO (JSON)
@enduml
```

---

#### Diagramme de séquence : Inscription d'un utilisateur (POST /api/auth/register)

```plantuml
@startuml
actor Client
participant "AuthController" as Ctrl
participant "AuthenticationService" as Svc
participant "UserRepository\n(MongoRepository)" as Repo
participant "PasswordEncoder" as Encoder
participant "JwtService" as Jwt
database "MongoDB" as DB

Client -> Ctrl : POST /api/auth/register\n{ email, password }
Ctrl -> Svc : register(RegisterRequest)

Svc -> Repo : existsByEmail(email)
Repo -> DB : Requête : email existe ?
DB --> Repo : false
Repo --> Svc : false (pas de doublon)

Svc -> Encoder : encode(password)
Encoder --> Svc : mot de passe hashé (BCrypt)

Svc -> Svc : User.builder()\n  .email(email)\n  .password(hashé)\n  .build()

Svc -> Repo : save(user)
Repo -> DB : Insérer dans "users"
DB --> Repo : User avec _id

Svc -> Jwt : generateToken(user)
Jwt --> Svc : token JWT

Svc --> Ctrl : AuthenticationResponse(token)
Ctrl --> Client : 201 Created + { "token": "eyJ..." }
@enduml
```

---

#### Diagramme de séquence : Connexion (POST /api/auth/login)

```plantuml
@startuml
actor Client
participant "AuthController" as Ctrl
participant "AuthenticationService" as Svc
participant "AuthenticationManager" as AuthMgr
participant "UserRepository\n(MongoRepository)" as Repo
participant "JwtService" as Jwt
database "MongoDB" as DB

Client -> Ctrl : POST /api/auth/login\n{ email, password }
Ctrl -> Svc : authenticate(AuthenticationRequest)

Svc -> AuthMgr : authenticate(\n  UsernamePasswordAuthenticationToken)
note right
  Spring Security vérifie le mot
  de passe via UserDetailsService
  (défini dans ApplicationConfig)
end note
AuthMgr -> Repo : findByEmail(email)
Repo -> DB : Chercher l'utilisateur
DB --> Repo : Document User
Repo --> AuthMgr : User (UserDetails)
AuthMgr -> AuthMgr : Vérifier password\nvs hash BCrypt
AuthMgr --> Svc : Authentication (succès)

Svc -> Repo : findByEmail(email)
Repo --> Svc : Optional<User>

Svc -> Jwt : generateToken(user)
Jwt --> Svc : token JWT

Svc --> Ctrl : AuthenticationResponse(token)
Ctrl --> Client : 200 OK + { "token": "eyJ..." }
@enduml
```

---

Passons maintenant au code de la correction, fichier par fichier.

---

**`docker-compose.yml`** (à la racine du projet)

```yaml
# ============================================================================
# Docker Compose — Définition de l'infrastructure locale de développement
# ============================================================================
# Ce fichier décrit tous les services nécessaires pour faire tourner l'app.
# Un seul "docker compose up -d" suffit à tout démarrer.
# ============================================================================

services:

  # --------------------------------------------------------------------------
  # SERVICE 1 : MongoDB — Notre base de données NoSQL
  # --------------------------------------------------------------------------
  mongodb:
    image: mongo:7                  # On utilise l'image officielle MongoDB v7
    container_name: mongo-db        # Nom du conteneur pour le repérer facilement
    ports:
      - "27017:27017"               # Expose le port MongoDB sur notre machine locale
    volumes:
      - mongo-data:/data/db         # CRUCIAL : volume nommé pour que les données
                                    # survivent à un "docker compose down"
    environment:
      MONGO_INITDB_DATABASE: doitnow  # Crée la base "doitnow" au 1er démarrage
    restart: unless-stopped         # Redémarre auto sauf si on fait "docker stop"

  # --------------------------------------------------------------------------
  # SERVICE 2 : Mongo Express — Interface web pour visualiser la BDD
  # --------------------------------------------------------------------------
  # Optionnel mais très pratique pour voir les documents sans ligne de commande.
  # Accessible sur http://localhost:8082
  # --------------------------------------------------------------------------
  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    ports:
      - "8082:8081"                 # ⚠️ On mappe sur 8082, car notre app Spring
                                    # Boot utilise déjà le port 8081
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://mongodb:27017/
      ME_CONFIG_BASICAUTH: "false"  # Pas de login/mot de passe (dev uniquement !)
    depends_on:
      - mongodb                     # Mongo Express attend que MongoDB soit lancé
    restart: unless-stopped

# Déclaration du volume nommé — Docker le gère, il persiste entre les redémarrages
volumes:
  mongo-data:
```

---

**`pom.xml`** (dépendance à ajouter)

```xml
<!-- Spring Data MongoDB — Le starter qui contient tout ce qu'il faut :
     - Le driver MongoDB pour Java
     - L'abstraction MongoRepository
     - L'autoconfiguration de la connexion
     On n'a besoin de rien d'autre : Spring Boot s'occupe de tout configurer. -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

---

**`application.properties`**

```properties
# Nom de l'application (apparaît dans les logs Spring Boot)
spring.application.name=doItNow

# Port du serveur — On utilise 8081 pour éviter les conflits avec d'autres apps
# ⚠️ Mongo Express est mappé sur 8082 dans docker-compose.yml pour cette raison
server.port=8081

# --------------------------------------------------------------------------
# Connexion à MongoDB
# --------------------------------------------------------------------------
# spring.data.mongodb.uri — C'est la propriété officielle de Spring Boot pour
# configurer la connexion MongoDB. Elle contient :
# - Le protocole : mongodb://
# - L'hôte et le port : localhost:27017 (notre conteneur Docker)
# - Le nom de la base de données : doitnow
# MongoDB créera automatiquement la base si elle n'existe pas.
# --------------------------------------------------------------------------
spring.data.mongodb.uri=mongodb://localhost:27017/doitnow
```

---

**`model/Task.java`** — Classe complète

```java
package com.example.doitnow.model;

import lombok.Data;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.mapping.Document;

// =============================================================================
// ENTITÉ TASK — Représente une tâche dans notre application
// =============================================================================
// Cette classe est à la fois :
// 1. Un POJO Java classique (grâce à @Data de Lombok)
// 2. Un "document" MongoDB (grâce à @Document de Spring Data)
//
// Spring Data se charge de la conversion automatique entre cet objet Java
// et le document JSON stocké dans MongoDB (c'est le mapping Objet-Document).
// =============================================================================

@Data
// @Data de Lombok génère automatiquement : getters, setters, toString(),
// equals(), hashCode(). On évite ainsi des dizaines de lignes de code répétitif.

@Document(collection = "tasks")
// @Document indique à Spring Data que cette classe correspond à une collection
// MongoDB. Le paramètre "collection" précise le nom exact de la collection.
// Sans ce paramètre, Spring utiliserait le nom de la classe en minuscules : "task".
public class Task {

    @Id
    // @Id marque ce champ comme la CLÉ PRIMAIRE du document MongoDB.
    // Quand on fait save() avec id = null, MongoDB génère automatiquement
    // un ObjectId unique (ex: "664f1a2b3c4d5e6f7a8b9c0d").
    // Spring Data mappe automatiquement notre champ "id" vers le champ "_id"
    // de MongoDB (convention de nommage).
    private String id;

    @Indexed
    // @Indexed demande à MongoDB de créer un INDEX sur ce champ.
    // POURQUOI ? Un index accélère les recherches. Sans index, pour trouver
    // toutes les tâches contenant "Spring" dans le titre, MongoDB devrait lire
    // CHAQUE document de la collection ("full scan"). Avec un index, il saute
    // directement aux documents pertinents.
    // C'est comme l'index à la fin d'un livre : on va directement à la bonne page.
    private String title;

    // Pas d'annotation spéciale ici — ces champs sont stockés tels quels.
    // Si description est null, MongoDB ne stockera PAS ce champ dans le document
    // (gain d'espace = un des avantages du NoSQL par rapport aux colonnes NULL en SQL).
    private String description;

    private boolean completed;
}
```

---

**`model/User.java`** — Classe complète

```java
package com.example.doitnow.model;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.List;

// =============================================================================
// ENTITÉ USER — Représente un utilisateur de l'application
// =============================================================================
// Cette classe a DEUX responsabilités :
// 1. Être un DOCUMENT MongoDB (stocké dans la collection "users")
// 2. Implémenter UserDetails de Spring Security pour l'authentification JWT
//
// C'est un compromis de conception : en production, on pourrait séparer ces
// deux responsabilités, mais pour notre application c'est un bon équilibre
// entre simplicité et fonctionnalité.
// =============================================================================

@Data
// Génère getters, setters, toString(), equals(), hashCode()

@Builder
// @Builder de Lombok génère un "Builder Pattern" pour créer des objets User
// de manière fluide et lisible :
//   User.builder().email("test@test.com").password("hash").build()
// C'est utilisé dans AuthenticationService lors de l'inscription.

@NoArgsConstructor
// Constructeur SANS arguments — OBLIGATOIRE pour Spring Data MongoDB.
// POURQUOI ? Quand Spring Data lit un document de la base, il doit d'abord
// créer une instance vide de User, puis remplir les champs un par un.
// Sans ce constructeur, Spring Data lèverait une exception au démarrage.

@AllArgsConstructor
// Constructeur AVEC tous les arguments — OBLIGATOIRE pour @Builder.
// POURQUOI ? Le pattern Builder de Lombok a besoin d'un constructeur qui
// accepte tous les champs pour pouvoir construire l'objet final.
// Sans lui, la compilation échouerait avec @Builder.

@Document(collection = "users")
// Mappe cette classe à la collection "users" dans MongoDB.
public class User implements UserDetails {
    // UserDetails est l'interface de Spring Security qui définit ce qu'est
    // un "utilisateur authentifiable". En l'implémentant, notre classe User
    // peut être utilisée directement par Spring Security pour l'authentification.

    @Id
    // Clé primaire — MongoDB génère un ObjectId automatiquement si null.
    private String id;

    @Indexed(unique = true)
    // @Indexed(unique = true) fait DEUX choses en une :
    // 1. Crée un INDEX pour accélérer les recherches par email
    //    (utilisé à chaque connexion via findByEmail)
    // 2. Ajoute une CONTRAINTE D'UNICITÉ au niveau de la base de données.
    //    Si on tente d'insérer un 2ème user avec le même email, MongoDB
    //    lèvera une DuplicateKeyException.
    //    C'est un filet de sécurité EN PLUS du check existsByEmail()
    //    fait dans AuthenticationService.
    private String email;

    private String password;

    // =========================================================================
    // IMPLÉMENTATION DE USERDETAILS
    // =========================================================================
    // Spring Security appelle ces méthodes pour vérifier les droits et l'état
    // du compte utilisateur lors de l'authentification.
    // =========================================================================

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        // Retourne la liste des RÔLES/PERMISSIONS de l'utilisateur.
        // List.of() = liste vide = pas de rôle spécifique.
        // Dans une app plus complexe, on aurait List.of(new SimpleGrantedAuthority("ROLE_USER"))
        // ou même un champ "roles" en base de données.
        return List.of();
    }

    @Override
    public String getUsername() {
        // Spring Security attend un "username" pour identifier l'utilisateur.
        // Dans notre cas, c'est l'EMAIL qui sert d'identifiant unique.
        // On "redirige" donc getUsername() vers notre champ email.
        return email;
    }

    // Les 4 méthodes suivantes permettent de gérer l'état du compte.
    // On retourne "true" pour tout car on n'a pas implémenté de gestion
    // d'expiration ou de verrouillage de compte. En production, on pourrait
    // ajouter des champs en base pour gérer ces états.

    @Override
    public boolean isAccountNonExpired() {
        return true; // Le compte n'expire jamais
    }

    @Override
    public boolean isAccountNonLocked() {
        return true; // Le compte n'est jamais verrouillé
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true; // Le mot de passe n'expire jamais
    }

    @Override
    public boolean isEnabled() {
        return true; // Le compte est toujours actif
    }
}
```

---

**`repository/TaskRepository.java`** — Interface complète

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Task;
import org.springframework.data.mongodb.repository.MongoRepository;

import java.util.List;

// =============================================================================
// TASKREPOSITORY — Interface d'accès aux données pour les tâches
// =============================================================================
// En étendant MongoRepository<Task, String>, on dit à Spring Data :
// "Génère-moi une implémentation complète pour manipuler des documents Task
// dont la clé primaire est de type String."
//
// MAGIE : Spring Data génère AUTOMATIQUEMENT une classe d'implémentation
// au démarrage de l'application. On n'écrit AUCUNE implémentation nous-mêmes !
//
// On hérite gratuitement de : save(), findAll(), findById(), deleteById(),
// count(), existsById(), et bien d'autres méthodes CRUD.
// =============================================================================

public interface TaskRepository extends MongoRepository<Task, String> {

    // -------------------------------------------------------------------------
    // QUERY METHODS — Des requêtes créées à partir du nom de la méthode
    // -------------------------------------------------------------------------
    // Spring Data analyse le nom de chaque méthode et génère la requête MongoDB
    // correspondante. C'est la convention de nommage qui fait tout le travail !
    // -------------------------------------------------------------------------

    // findByCompleted(boolean completed)
    // → Spring Data comprend : "trouve tous les documents dont le champ 'completed'
    //   est égal à la valeur passée en paramètre"
    // → Requête MongoDB générée : { "completed": true } ou { "completed": false }
    // UTILITÉ : Permet de filtrer les tâches terminées ou non terminées.
    List<Task> findByCompleted(boolean completed);

    // findByTitleContainingIgnoreCase(String keyword)
    // → "Containing" = le titre CONTIENT le mot-clé (équivalent du LIKE %keyword% en SQL)
    // → "IgnoreCase" = la recherche ne tient pas compte des majuscules/minuscules
    // → Requête MongoDB générée : { "title": { $regex: "keyword", $options: "i" } }
    // UTILITÉ : Permet à l'utilisateur de chercher une tâche par mot-clé.
    List<Task> findByTitleContainingIgnoreCase(String keyword);
}
```

---

**`repository/UserRepository.java`** — Interface complète

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.User;
import org.springframework.data.mongodb.repository.MongoRepository;

import java.util.Optional;

// =============================================================================
// USERREPOSITORY — Interface d'accès aux données pour les utilisateurs
// =============================================================================
// Même principe que TaskRepository : on étend MongoRepository et Spring Data
// génère tout automatiquement. On ajoute juste les query methods dont on a besoin.
// =============================================================================

public interface UserRepository extends MongoRepository<User, String> {

    // findByEmail(String email)
    // → Requête MongoDB : { "email": "valeur" }
    // → Retourne Optional<User> : soit l'utilisateur existe (Optional.of(user)),
    //   soit il n'existe pas (Optional.empty()).
    //
    // POURQUOI Optional ? C'est une bonne pratique Java pour éviter les NullPointerException.
    // Au lieu de retourner null quand l'utilisateur n'existe pas, on retourne un "conteneur vide".
    // L'appelant est OBLIGÉ de gérer les deux cas (présent/absent), ce qui rend le code plus sûr.
    //
    // UTILISATION : Appelée par Spring Security (via ApplicationConfig) pour charger
    // un utilisateur lors de l'authentification. Aussi utilisée dans AuthenticationService
    // après une connexion réussie pour générer le JWT.
    Optional<User> findByEmail(String email);

    // existsByEmail(String email)
    // → Retourne true si un document avec cet email existe, false sinon.
    // → Plus performant que findByEmail() quand on n'a pas besoin de l'objet User :
    //   MongoDB n'a pas besoin de lire et transférer tout le document.
    //
    // UTILISATION : Appelée dans AuthenticationService.register() pour vérifier
    // qu'un email n'est pas déjà utilisé AVANT de tenter l'insertion.
    // C'est une vérification "applicative" qui vient EN PLUS de la contrainte
    // d'unicité (@Indexed(unique=true)) sur le champ email.
    boolean existsByEmail(String email);
}
```

---

**`dto/CreateTaskDTO.java`** — DTO pour la création de tâche

```java
package com.example.doitnow.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.Data;

// =============================================================================
// CREATETASKDTO — Data Transfer Object pour la CRÉATION d'une tâche
// =============================================================================
// POURQUOI un DTO séparé pour la création ?
//
// Quand un client crée une tâche, il ne doit fournir QUE le titre et
// la description. Il ne doit PAS pouvoir choisir l'ID (généré par MongoDB)
// ni le statut "completed" (qui est false par défaut).
//
// Si on utilisait directement l'entité Task comme paramètre du endpoint POST,
// un client malveillant pourrait envoyer { "id": "xxx", "completed": true }
// et contourner notre logique métier.
//
// Le DTO agit comme un FILTRE : il n'expose que les champs autorisés.
// =============================================================================

@Data
public class CreateTaskDTO {

    @NotBlank(message = "Le titre est obligatoire.")
    // @NotBlank vérifie que le titre :
    // - N'est pas null
    // - N'est pas une chaîne vide ""
    // - N'est pas que des espaces "   "
    // Si la validation échoue, Spring renvoie automatiquement une erreur 400
    // avec le message spécifié (géré par GlobalExceptionHandler).
    @Size(min = 3, max = 100, message = "Le titre doit contenir entre 3 et 100 caractères.")
    // @Size impose des limites sur la longueur du texte.
    // POURQUOI ? Pour éviter des titres trop courts ("a") ou trop longs
    // qui pourraient poser des problèmes d'affichage ou de stockage.
    private String title;

    @Size(max = 500, message = "La description ne peut pas dépasser 500 caractères.")
    // La description est OPTIONNELLE (pas de @NotBlank), mais si elle est
    // fournie, elle ne doit pas dépasser 500 caractères.
    private String description;
}
```

---

**`dto/TaskDTO.java`** — DTO pour la lecture/mise à jour

```java
package com.example.doitnow.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import lombok.Data;

// =============================================================================
// TASKDTO — Data Transfer Object pour la LECTURE et la MISE À JOUR d'une tâche
// =============================================================================
// Ce DTO est utilisé en SORTIE (quand on renvoie une tâche au client) et en
// ENTRÉE (quand le client met à jour une tâche via PUT).
//
// Il contient TOUS les champs visibles par le client, y compris l'ID
// (utile pour l'affichage) et le statut "completed" (modifiable via PUT).
//
// DIFFÉRENCE avec CreateTaskDTO :
// - CreateTaskDTO : utilisé uniquement pour POST (création)
//   → Pas d'id, pas de completed (valeurs par défaut)
// - TaskDTO : utilisé pour GET (lecture) et PUT (mise à jour)
//   → Contient id et completed
// =============================================================================

@Data
public class TaskDTO {

    // L'ID est en lecture seule pour le client (rempli par le service).
    // En PUT, même si le client envoie un id dans le body, on utilise
    // celui de l'URL (@PathVariable) pour identifier la tâche à modifier.
    private String id;

    @NotBlank(message = "Le titre ne peut pas être vide.")
    private String title;

    private String description;

    @NotNull(message = "Le statut 'completed' est obligatoire.")
    // @NotNull (et non @NotBlank) car "completed" est un boolean.
    // @NotBlank ne fonctionne que sur les String.
    // En PUT, le client DOIT préciser si la tâche est complétée ou non.
    private boolean completed;
}
```

---

**`dto/auth/RegisterRequest.java`** — DTO pour l'inscription

```java
package com.example.doitnow.dto.auth;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

// =============================================================================
// REGISTERREQUEST — DTO pour l'inscription d'un nouvel utilisateur
// =============================================================================
// POURQUOI ne pas utiliser directement l'entité User ?
//
// 1. SÉCURITÉ : On ne veut pas que le client puisse définir l'ID, les rôles,
//    ou tout autre champ interne de User. Le DTO expose UNIQUEMENT email/password.
//
// 2. DÉCOUPLAGE : Si demain on ajoute des champs à User (ex: avatar, roles),
//    le contrat de l'API d'inscription ne change pas. Le client envoie toujours
//    juste email + password.
//
// 3. CLARTÉ : En lisant le code du Controller, on voit immédiatement quelles
//    données sont attendues : un RegisterRequest, pas un User complet.
// =============================================================================

@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class RegisterRequest {
    private String email;
    private String password;
}
```

---

**`dto/auth/AuthenticationRequest.java`** — DTO pour la connexion

```java
package com.example.doitnow.dto.auth;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

// =============================================================================
// AUTHENTICATIONREQUEST — DTO pour la connexion d'un utilisateur existant
// =============================================================================
// Structurellement identique à RegisterRequest, mais il a un NOM DIFFÉRENT
// pour des raisons de CLARTÉ et d'ÉVOLUTIVITÉ :
// - Demain, RegisterRequest pourrait exiger un champ "confirmPassword"
// - AuthenticationRequest pourrait ajouter un champ "rememberMe"
// Avoir deux classes séparées permet cette évolution indépendante.
// =============================================================================

@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AuthenticationRequest {
    private String email;
    private String password;
}
```

---

**`dto/auth/AuthenticationResponse.java`** — DTO pour la réponse d'authentification

```java
package com.example.doitnow.dto.auth;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

// =============================================================================
// AUTHENTICATIONRESPONSE — DTO pour la réponse après inscription ou connexion
// =============================================================================
// Utilisé en SORTIE par les endpoints /register et /login.
// Contient uniquement le token JWT que le client devra inclure dans le header
// "Authorization: Bearer <token>" pour toutes les requêtes suivantes.
// =============================================================================

@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AuthenticationResponse {
    // Le token JWT généré par JwtService.
    // Le client le stocke (en mémoire, localStorage, cookie...)
    // et l'envoie dans le header Authorization de chaque requête protégée.
    private String token;
}
```

---

**`service/TaskService.java`** — Classe complète (avec le bonus recherche)

```java
package com.example.doitnow.service;

import com.example.doitnow.dto.CreateTaskDTO;
import com.example.doitnow.dto.TaskDTO;
import com.example.doitnow.exception.ResourceNotFoundException;
import com.example.doitnow.model.Task;
import com.example.doitnow.repository.TaskRepository;
import org.springframework.stereotype.Service;

import java.util.List;

// =============================================================================
// TASKSERVICE — Couche métier pour la gestion des tâches
// =============================================================================
// Rôle : Contenir toute la LOGIQUE MÉTIER liée aux tâches.
//
// Ce service fait le PONT entre :
// - Le Controller (qui reçoit/envoie des DTO)
// - Le Repository (qui manipule des entités Task)
//
// Il s'occupe de :
// 1. Convertir les DTO en entités (et inversement)
// 2. Appliquer les règles métier (ex: completed = false à la création)
// 3. Déléguer la persistance au Repository
// 4. Gérer les cas d'erreur (tâche non trouvée → exception)
// =============================================================================

@Service
// @Service est un stéréotype Spring qui marque cette classe comme un "bean de service".
// Spring la détecte automatiquement et en crée une instance unique (singleton)
// qui sera injectée partout où elle est nécessaire.
public class TaskService {

    private final TaskRepository taskRepository;
    // Le repository est déclaré en "final" → il DOIT être initialisé dans le
    // constructeur et ne changera jamais. C'est une bonne pratique d'immutabilité.

    // -------------------------------------------------------------------------
    // INJECTION DE DÉPENDANCE PAR CONSTRUCTEUR
    // -------------------------------------------------------------------------
    // Spring détecte que ce constructeur a besoin d'un TaskRepository.
    // Il cherche dans ses beans un objet qui correspond et l'injecte ici.
    // Grâce à MongoRepository, c'est l'implémentation générée par Spring Data
    // qui sera injectée — on ne l'a jamais écrite nous-mêmes !
    // -------------------------------------------------------------------------
    public TaskService(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }

    // ===================== OPÉRATIONS CRUD =====================

    // Récupérer TOUTES les tâches
    public List<TaskDTO> getAllTasks() {
        return taskRepository.findAll()  // Appelle MongoDB pour récupérer tous les documents
                .stream()                // Crée un flux Java pour transformer chaque élément
                .map(this::toDTO)        // Convertit chaque Task en TaskDTO
                .toList();               // Collecte le tout en liste
        // POURQUOI stream().map() ? C'est une approche fonctionnelle et concise.
        // Équivalent impératif :
        //   List<TaskDTO> dtos = new ArrayList<>();
        //   for (Task task : taskRepository.findAll()) { dtos.add(toDTO(task)); }
        //   return dtos;
    }

    // Récupérer UNE tâche par son ID
    public TaskDTO getTaskById(String id) {
        Task task = taskRepository.findById(id)
                // findById retourne un Optional<Task> — il peut être vide si l'ID n'existe pas.
                .orElseThrow(() -> new ResourceNotFoundException(
                        "Tâche non trouvée avec l'id : " + id));
                // orElseThrow : si l'Optional est vide, on lance notre exception personnalisée.
                // Le GlobalExceptionHandler la captera et renverra une réponse HTTP 404.
        return toDTO(task);
    }

    // Créer une NOUVELLE tâche
    public TaskDTO createTask(CreateTaskDTO createTaskDTO) {
        // On crée un objet Task "vide" et on le remplit à partir du DTO.
        // On NE copie PAS l'id (il sera généré par MongoDB)
        // et on force completed à false (une nouvelle tâche n'est jamais terminée).
        Task task = new Task();
        task.setTitle(createTaskDTO.getTitle());
        task.setDescription(createTaskDTO.getDescription());
        task.setCompleted(false);
        // POURQUOI setCompleted(false) explicitement ?
        // Même si false est la valeur par défaut d'un boolean en Java,
        // l'écrire explicitement rend l'INTENTION claire pour le lecteur du code.

        Task saved = taskRepository.save(task);
        // save() fait DEUX choses selon le contexte :
        // - Si l'id est null → INSERT (création d'un nouveau document)
        // - Si l'id existe → UPDATE (mise à jour du document existant)
        // Ici, l'id est null donc c'est un INSERT. MongoDB génère un _id unique.

        return toDTO(saved);
        // On retourne le DTO avec l'ID généré, pour que le client le connaisse.
    }

    // Mettre à jour une tâche EXISTANTE
    public TaskDTO updateTask(String id, TaskDTO taskDTO) {
        // Étape 1 : Vérifier que la tâche existe (sinon → 404)
        Task existingTask = taskRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException(
                        "Tâche non trouvée avec l'id : " + id));

        // Étape 2 : Mettre à jour les champs avec les valeurs du DTO
        existingTask.setTitle(taskDTO.getTitle());
        existingTask.setDescription(taskDTO.getDescription());
        existingTask.setCompleted(taskDTO.isCompleted());
        // IMPORTANT : On ne touche PAS à existingTask.setId().
        // L'objet existingTask a déjà le bon ID (celui de la BDD).

        // Étape 3 : Sauvegarder (cette fois, id n'est PAS null → UPDATE)
        Task updated = taskRepository.save(existingTask);
        return toDTO(updated);
    }

    // Supprimer une tâche
    public void deleteTask(String id) {
        // On vérifie d'abord que la tâche existe pour donner un message d'erreur clair.
        // Sans cette vérification, deleteById ne lèverait aucune erreur si l'ID n'existe pas.
        Task existingTask = taskRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException(
                        "Tâche non trouvée avec l'id : " + id));
        taskRepository.deleteById(existingTask.getId());
    }

    // ===================== BONUS : RECHERCHE =====================

    // Filtrer les tâches par statut (terminées ou non)
    public List<TaskDTO> getTasksByCompleted(boolean completed) {
        return taskRepository.findByCompleted(completed)  // Query method !
                .stream()
                .map(this::toDTO)
                .toList();
    }

    // Rechercher par mot-clé dans le titre
    public List<TaskDTO> searchTasksByTitle(String keyword) {
        return taskRepository.findByTitleContainingIgnoreCase(keyword)  // Query method !
                .stream()
                .map(this::toDTO)
                .toList();
    }

    // ===================== MÉTHODE UTILITAIRE =====================

    // Convertit une entité Task en TaskDTO
    private TaskDTO toDTO(Task task) {
        // POURQUOI cette conversion ?
        // On ne veut pas exposer directement l'entité Task au client.
        // Le DTO est un "contrat" entre l'API et le client. Si demain on ajoute
        // un champ interne à Task (ex: userId, createdAt), le client ne le verra
        // pas tant qu'on ne l'ajoute pas au DTO.
        TaskDTO dto = new TaskDTO();
        dto.setId(task.getId());
        dto.setTitle(task.getTitle());
        dto.setDescription(task.getDescription());
        dto.setCompleted(task.isCompleted());
        return dto;
    }
}
```

---

**`service/AuthenticationService.java`** — Classe complète

```java
package com.example.doitnow.service;

import com.example.doitnow.dto.auth.AuthenticationRequest;
import com.example.doitnow.dto.auth.AuthenticationResponse;
import com.example.doitnow.dto.auth.RegisterRequest;
import com.example.doitnow.model.User;
import com.example.doitnow.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

// =============================================================================
// AUTHENTICATIONSERVICE — Logique métier d'inscription et de connexion
// =============================================================================
// Ce service orchestre tout le processus d'authentification :
// 1. Inscription : vérifier le doublon, hasher le mot de passe, sauvegarder, générer le JWT
// 2. Connexion : vérifier les credentials, charger l'utilisateur, générer le JWT
//
// Il dépend de 4 composants injectés par Spring :
// - UserRepository : accès à la collection "users" dans MongoDB
// - PasswordEncoder : pour hasher les mots de passe (BCrypt)
// - JwtService : pour générer les tokens JWT
// - AuthenticationManager : pour vérifier les credentials (Spring Security)
// =============================================================================

@Service
@RequiredArgsConstructor
// @RequiredArgsConstructor de Lombok génère un constructeur avec TOUS les champs "final".
// C'est un raccourci pour l'injection de dépendances par constructeur.
// Équivalent à écrire un constructeur avec 4 paramètres manuellement.
public class AuthenticationService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;

    // =========================================================================
    // INSCRIPTION — Créer un nouveau compte utilisateur
    // =========================================================================
    public AuthenticationResponse register(RegisterRequest request) {

        // ÉTAPE 1 : Vérifier que l'email n'est pas déjà utilisé
        // ---------------------------------------------------------------
        // existsByEmail() est une query method de notre UserRepository.
        // C'est plus PERFORMANT que findByEmail() car MongoDB n'a pas besoin
        // de charger le document complet — il vérifie juste l'existence.
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Un compte avec cet email existe déjà");
            // En production, on créerait une exception personnalisée
            // (ex: EmailAlreadyExistsException) avec un handler dédié.
        }

        // ÉTAPE 2 : Construire l'objet User avec le mot de passe HASHÉ
        // ---------------------------------------------------------------
        var user = User.builder()
                // Le pattern Builder rend la création d'objet lisible et fluide.
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword()))
                // ⚠️ CRITIQUE : On ne stocke JAMAIS le mot de passe en clair !
                // passwordEncoder.encode() utilise BCrypt pour créer un hash irréversible.
                // Même si la base de données est compromise, les mots de passe restent protégés.
                // BCrypt inclut un "salt" aléatoire : deux utilisateurs avec le même mot de passe
                // auront des hashs différents.
                .build();

        // ÉTAPE 3 : Sauvegarder en base de données
        // ---------------------------------------------------------------
        userRepository.save(user);
        // save() avec id=null → INSERT dans MongoDB.
        // Si l'email est déjà pris malgré notre check (cas de concurrence),
        // la contrainte @Indexed(unique=true) de MongoDB lèvera une DuplicateKeyException.

        // ÉTAPE 4 : Générer un token JWT et le retourner
        // ---------------------------------------------------------------
        var jwtToken = jwtService.generateToken(user);
        // On génère le token immédiatement pour que l'utilisateur soit
        // "connecté" dès l'inscription, sans avoir à faire un login séparé.
        return AuthenticationResponse.builder()
                .token(jwtToken)
                .build();
    }

    // =========================================================================
    // CONNEXION — Authentifier un utilisateur existant
    // =========================================================================
    public AuthenticationResponse authenticate(AuthenticationRequest request) {

        // ÉTAPE 1 : Vérifier les credentials via Spring Security
        // ---------------------------------------------------------------
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getEmail(),
                        request.getPassword()
                )
        );
        // QUE SE PASSE-T-IL ICI ?
        // 1. Spring Security appelle notre UserDetailsService (défini dans ApplicationConfig)
        // 2. UserDetailsService appelle userRepository.findByEmail(email)
        // 3. Spring Security compare le mot de passe envoyé avec le hash en BDD
        // 4. Si les credentials sont invalides → BadCredentialsException (HTTP 401)
        //
        // On n'a PAS besoin de gérer la comparaison de mot de passe nous-mêmes !

        // ÉTAPE 2 : Charger l'utilisateur pour générer le JWT
        // ---------------------------------------------------------------
        var user = userRepository.findByEmail(request.getEmail())
                .orElseThrow();
        // À ce stade, on SAIT que l'utilisateur existe (sinon l'étape 1 aurait échoué).
        // orElseThrow() sans argument lance NoSuchElementException — acceptable ici
        // car c'est un cas qui ne devrait jamais arriver.

        // ÉTAPE 3 : Générer et retourner le token JWT
        // ---------------------------------------------------------------
        var jwtToken = jwtService.generateToken(user);
        return AuthenticationResponse.builder()
                .token(jwtToken)
                .build();
    }
}
```

---

**`service/UserService.java`** — Classe complète

```java
package com.example.doitnow.service;

import com.example.doitnow.model.User;
import com.example.doitnow.repository.UserRepository;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

// =============================================================================
// USERSERVICE — Service de gestion des utilisateurs
// =============================================================================
// Ce service a DEUX rôles :
// 1. Fournir une méthode d'inscription (register)
// 2. Implémenter UserDetailsService pour Spring Security
//
// NOTE : Dans notre application, la logique d'inscription principale est dans
// AuthenticationService (qui utilise les DTOs et génère un JWT directement).
// UserService est conservé pour :
// - L'implémentation de UserDetailsService (nécessaire pour Spring Security)
// - Un éventuel usage futur (profil utilisateur, administration, etc.)
// =============================================================================

@Service
public class UserService implements UserDetailsService {
    // UserDetailsService est une interface de Spring Security.
    // Elle a UNE SEULE méthode : loadUserByUsername(String username).
    // Spring Security l'appelle automatiquement lors de l'authentification.

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public UserService(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    // Inscription d'un nouvel utilisateur (version simplifiée)
    public User register(User user) {
        // Encoder le mot de passe AVANT de le sauvegarder
        user.setPassword(passwordEncoder.encode(user.getPassword()));
        user.setId(null); // Laisser MongoDB générer l'ID
        return userRepository.save(user);
    }

    // Méthode requise par Spring Security (UserDetailsService)
    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        // Spring Security appelle cette méthode avec le "username" fourni par
        // l'utilisateur. Dans notre cas, le "username" est en réalité l'email.
        return userRepository.findByEmail(email)
                .orElseThrow(() -> new UsernameNotFoundException(
                        "Utilisateur non trouvé avec l'email : " + email));
        // Si l'email n'existe pas en base, on lance UsernameNotFoundException.
        // Spring Security intercepte cette exception et renvoie un HTTP 401.
    }
}
```

---

**`controller/TaskController.java`** — Classe complète (avec le bonus recherche)

```java
package com.example.doitnow.controller;

import com.example.doitnow.dto.CreateTaskDTO;
import com.example.doitnow.dto.TaskDTO;
import com.example.doitnow.service.TaskService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

// =============================================================================
// TASKCONTROLLER — Point d'entrée HTTP pour la gestion des tâches
// =============================================================================
// Ce controller expose les endpoints REST pour les opérations CRUD sur les tâches.
// Il ne contient AUCUNE logique métier — tout est délégué au TaskService.
//
// Tous les endpoints sous /api/tasks sont PROTÉGÉS par JWT (configuré dans
// SecurityConfig). Le client doit envoyer un header "Authorization: Bearer <token>".
//
// FLUX : Requête HTTP → Controller → Service → Repository → MongoDB
// =============================================================================

@RestController
// @RestController = @Controller + @ResponseBody
// Chaque méthode retourne directement un objet qui sera sérialisé en JSON.

@RequestMapping("/api/tasks")
// Préfixe commun à tous les endpoints de ce controller.
// Toutes les méthodes ci-dessous ont des URLs qui commencent par /api/tasks.
public class TaskController {

    private final TaskService taskService;

    // Injection du service par constructeur
    public TaskController(TaskService taskService) {
        this.taskService = taskService;
    }

    // GET /api/tasks — Récupérer toutes les tâches
    @GetMapping
    public ResponseEntity<List<TaskDTO>> getAllTasks() {
        // ResponseEntity permet de contrôler finement la réponse HTTP
        // (status code, headers, body). ResponseEntity.ok() = HTTP 200.
        return ResponseEntity.ok(taskService.getAllTasks());
    }

    // GET /api/tasks/{id} — Récupérer une tâche par ID
    @GetMapping("/{id}")
    public ResponseEntity<TaskDTO> getTaskById(@PathVariable String id) {
        // @PathVariable extrait la valeur de {id} dans l'URL.
        // Ex: GET /api/tasks/abc123 → id = "abc123"
        return ResponseEntity.ok(taskService.getTaskById(id));
    }

    // POST /api/tasks — Créer une nouvelle tâche
    @PostMapping
    public ResponseEntity<TaskDTO> createTask(@Valid @RequestBody CreateTaskDTO createTaskDTO) {
        // @Valid déclenche la VALIDATION des annotations du DTO (@NotBlank, @Size).
        // Si la validation échoue, Spring renvoie automatiquement un HTTP 400
        // avec les messages d'erreur (grâce à notre GlobalExceptionHandler).
        //
        // @RequestBody demande à Spring de DÉSÉRIALISER le JSON du body de la
        // requête en un objet CreateTaskDTO.
        //
        // On utilise CreateTaskDTO (pas TaskDTO) car à la création, le client
        // ne fournit que le titre et la description.
        TaskDTO createdTask = taskService.createTask(createTaskDTO);
        return ResponseEntity.status(HttpStatus.CREATED).body(createdTask);
        // HTTP 201 CREATED est le code approprié pour la création d'une ressource.
        // C'est plus correct que 200 OK, car ça indique explicitement qu'une
        // nouvelle ressource a été créée.
    }

    // PUT /api/tasks/{id} — Mettre à jour une tâche
    @PutMapping("/{id}")
    public ResponseEntity<TaskDTO> updateTask(
            @PathVariable String id,
            @Valid @RequestBody TaskDTO taskDTO) {
        // On utilise TaskDTO (pas CreateTaskDTO) car la mise à jour inclut
        // le champ "completed" que le client peut modifier.
        return ResponseEntity.ok(taskService.updateTask(id, taskDTO));
    }

    // DELETE /api/tasks/{id} — Supprimer une tâche
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteTask(@PathVariable String id) {
        taskService.deleteTask(id);
        return ResponseEntity.noContent().build();
        // HTTP 204 NO CONTENT = "Suppression réussie, rien à retourner."
        // C'est la convention REST pour les suppressions.
    }

    // ===================== BONUS : ENDPOINT DE RECHERCHE =====================

    // GET /api/tasks/search?completed=true — Filtrer par statut
    // GET /api/tasks/search?keyword=MongoDB — Rechercher par mot-clé
    @GetMapping("/search")
    public ResponseEntity<List<TaskDTO>> searchTasks(
            @RequestParam(required = false) Boolean completed,
            @RequestParam(required = false) String keyword) {
        // @RequestParam extrait les paramètres de la query string.
        // "required = false" signifie que le paramètre est OPTIONNEL.
        //
        // POURQUOI Boolean (objet) et non boolean (primitif) pour "completed" ?
        // Parce qu'un boolean primitif ne peut pas être null. Or, on a besoin
        // de distinguer "le paramètre n'a pas été envoyé" (null) de "le paramètre
        // vaut false". Avec le type objet Boolean, null signifie "absent".

        if (completed != null) {
            return ResponseEntity.ok(taskService.getTasksByCompleted(completed));
        }
        if (keyword != null && !keyword.isBlank()) {
            return ResponseEntity.ok(taskService.searchTasksByTitle(keyword));
        }
        // Si aucun critère de recherche n'est fourni, retourner toutes les tâches.
        return ResponseEntity.ok(taskService.getAllTasks());
    }
}
```

---

**`controller/AuthController.java`** — Classe complète

```java
package com.example.doitnow.controller;

import com.example.doitnow.dto.auth.AuthenticationRequest;
import com.example.doitnow.dto.auth.AuthenticationResponse;
import com.example.doitnow.dto.auth.RegisterRequest;
import com.example.doitnow.service.AuthenticationService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

// =============================================================================
// AUTHCONTROLLER — Endpoints d'authentification (inscription et connexion)
// =============================================================================
// Ces endpoints sont PUBLICS (pas besoin de JWT pour y accéder).
// C'est configuré dans SecurityConfig :
//   .requestMatchers("/api/auth/**").permitAll()
//
// POURQUOI publics ? Parce qu'un utilisateur qui n'est pas encore inscrit
// ou connecté ne possède pas encore de token JWT. Il doit pouvoir accéder
// à /register et /login pour en obtenir un.
// =============================================================================

@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthenticationService authenticationService;

    // POST /api/auth/register — Inscription d'un nouvel utilisateur
    @PostMapping("/register")
    public ResponseEntity<AuthenticationResponse> register(
            @RequestBody RegisterRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(authenticationService.register(request));
        // Retourne HTTP 201 + le JWT. Le client est immédiatement "connecté"
        // après l'inscription, sans avoir besoin de faire un login séparé.
    }

    // POST /api/auth/login — Connexion d'un utilisateur existant
    @PostMapping("/login")
    public ResponseEntity<AuthenticationResponse> login(
            @RequestBody AuthenticationRequest request) {
        return ResponseEntity.ok(authenticationService.authenticate(request));
        // Retourne HTTP 200 + le JWT si les credentials sont valides.
        // Si les credentials sont invalides, AuthenticationManager lève une
        // exception qui est gérée par Spring Security (→ HTTP 401).
    }
}
```

---

**`config/ApplicationConfig.java`** — Configuration Spring Security et beans

```java
package com.example.doitnow.config;

import com.example.doitnow.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

// =============================================================================
// APPLICATIONCONFIG — Configuration centrale de l'application
// =============================================================================
// Cette classe @Configuration définit les "beans" nécessaires au bon
// fonctionnement de Spring Security avec notre système JWT + MongoDB.
//
// Un BEAN est un objet géré par Spring. En le déclarant ici avec @Bean,
// Spring le crée au démarrage et l'injecte partout où il est nécessaire.
// =============================================================================

@Configuration
@RequiredArgsConstructor
public class ApplicationConfig {

    private final UserRepository userRepository;
    // On injecte le UserRepository pour pouvoir chercher les utilisateurs
    // dans MongoDB lors de l'authentification.

    @Bean
    public UserDetailsService userDetailsService() {
        // Ce bean définit COMMENT Spring Security charge un utilisateur
        // à partir de son "username" (dans notre cas, l'email).
        //
        // C'est une lambda qui implémente l'interface UserDetailsService
        // (qui n'a qu'une seule méthode : loadUserByUsername).
        //
        // Spring Security appelle cette méthode chaque fois qu'il doit
        // vérifier les credentials d'un utilisateur (login, validation JWT, etc.)
        return username -> userRepository.findByEmail(username)
                .orElseThrow(() ->
                        new UsernameNotFoundException("Utilisateur non trouvé"));
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        // L'AuthenticationProvider est le composant qui effectue la vérification
        // des credentials. DaoAuthenticationProvider utilise un UserDetailsService
        // et un PasswordEncoder pour :
        // 1. Charger l'utilisateur depuis la BDD (via userDetailsService)
        // 2. Comparer le mot de passe fourni avec le hash stocké (via passwordEncoder)
        DaoAuthenticationProvider authProvider =
                new DaoAuthenticationProvider(userDetailsService());
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
    }

    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration config) throws Exception {
        // L'AuthenticationManager est le point d'entrée pour déclencher
        // l'authentification. C'est lui qu'on appelle dans AuthenticationService
        // avec authenticationManager.authenticate(...).
        return config.getAuthenticationManager();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        // BCrypt est l'algorithme de hashage recommandé pour les mots de passe.
        // Il est LENT par conception (pour décourager les attaques par force brute)
        // et inclut un SALT aléatoire dans chaque hash.
        return new BCryptPasswordEncoder();
    }
}
```

---

**`exception/ResourceNotFoundException.java`** — Exception personnalisée

```java
package com.example.doitnow.exception;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

// =============================================================================
// RESOURCENOTFOUNDEXCEPTION — Exception métier "ressource non trouvée"
// =============================================================================
// Cette exception est lancée quand on cherche une tâche ou un utilisateur
// par ID et qu'il n'existe pas en base de données.
//
// @ResponseStatus(HttpStatus.NOT_FOUND) fait que si cette exception n'est
// pas interceptée par un handler spécifique, Spring renverra automatiquement
// un HTTP 404. Mais dans notre cas, le GlobalExceptionHandler la capture
// et construit une réponse JSON structurée avec le message d'erreur.
// =============================================================================

@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException {
    // On étend RuntimeException (et non Exception) pour que ce soit une
    // "unchecked exception". Cela signifie qu'on n'est pas obligé de la
    // déclarer dans les signatures de méthodes avec "throws".
    // C'est la convention pour les exceptions métier dans Spring Boot.

    public ResourceNotFoundException(String message) {
        super(message);
        // Le message sera récupéré par GlobalExceptionHandler via getMessage()
        // et renvoyé au client dans la réponse JSON.
    }
}
```

---

Le reste de l'application (configuration de sécurité `SecurityConfig`, `JwtAuthenticationFilter`, `JwtService`) **ne nécessite aucune modification**. L'injection de dépendances de Spring va détecter qu'il doit maintenant injecter l'implémentation `MongoRepository` générée par Spring Data au lieu de notre ancienne classe `InMemory...`.

#### Récapitulatif : flux complet de l'application après migration

```plantuml
@startuml
skinparam actorStyle awesome

package "Client (Postman, Frontend...)" {
  actor Utilisateur
}

package "Spring Boot Application (port 8081)" {

  package "Couche Controller" #E8DAEF {
    [AuthController\n/api/auth/**\n(public)]
    [TaskController\n/api/tasks/**\n(protégé JWT)]
  }

  package "Couche Service" #FCE4D6 {
    [AuthenticationService]
    [TaskService]
    [JwtService]
  }

  package "Couche Repository" #E2EFDA {
    [UserRepository\nextends MongoRepository]
    [TaskRepository\nextends MongoRepository]
  }

  package "Sécurité" #FDE9D9 {
    [JwtAuthFilter]
    [SecurityConfig]
  }
}

database "MongoDB\n(Docker, port 27017)" as DB {
  [Collection: users]
  [Collection: tasks]
}

Utilisateur --> [JwtAuthFilter] : Requête HTTP\n+ Bearer Token
[JwtAuthFilter] --> [AuthController]
[JwtAuthFilter] --> [TaskController]

[AuthController] --> [AuthenticationService]
[TaskController] --> [TaskService]

[AuthenticationService] --> [UserRepository]
[AuthenticationService] --> [JwtService]
[TaskService] --> [TaskRepository]

[UserRepository] --> [Collection: users]
[TaskRepository] --> [Collection: tasks]

@enduml
```

> **Point clé à retenir :** Grâce à la programmation orientée interface et à l'injection de dépendances, nous avons pu changer complètement notre couche de persistance (de la mémoire vers MongoDB) sans toucher à une seule ligne de code dans les Services et les Controllers. C'est la preuve concrète que notre architecture en couches fonctionne parfaitement.

---

## Auto-évaluation

<tabs>
<tab title="Questions">

<h3>Questions ouvertes</h3>

1.  Quel est l'avantage principal d'utiliser une interface comme `MongoRepository` plutôt que d'écrire soi-même les requêtes vers la base de données ?
2.  Expliquez ce qu'est un index dans une base de données et pourquoi il est important pour les performances.

<h3>Questions à choix multiple</h3>

3. Quelle annotation est utilisée pour mapper une classe Java à une collection MongoDB ?
    * a) `@Collection`
    * b) `@Entity`
    * c) `@Document`
    * d) `@Table`

4. Si vous définissez une méthode `List<User> findByLastName(String name);` dans une interface qui étend
   `MongoRepository`, que fera Spring Data ?
    * a) Lever une erreur car la méthode n'est pas implémentée.
    * b) Retourner une liste vide.
    * c) Générer et exécuter automatiquement une requête pour trouver les utilisateurs par leur nom de famille.
    * d) Attendre que vous créiez une classe d'implémentation.

5. Dans la chaîne de connexion `mongodb://localhost:27017/doitnow`, que représente `doitnow` ?
    * a) Le nom d'utilisateur.
    * b) Le nom de la collection.
    * c) Le nom de la base de données.
    * d) Le nom du conteneur Docker.

</tab>
<tab title="Corrections">
<h3>Réponses aux questions ouvertes</h3>
<ol>
<li>
L'avantage principal de <code>MongoRepository</code> est l'<strong>abstraction</strong> et la <strong>productivité</strong>. Spring Data génère automatiquement le code d'accès aux données (le "boilerplate") pour les opérations CRUD de base. Cela permet au développeur de se concentrer sur la logique métier plutôt que sur l'écriture de requêtes SQL ou de commandes MongoDB. De plus, cela rend le code moins sujet aux erreurs et plus facile à maintenir.
</li>
<li>
Un index est une structure de données spéciale qui stocke une petite partie des données de la collection dans une forme facile à parcourir. Il permet à la base de données de trouver rapidement les documents correspondant à une requête sans avoir à scanner chaque document de la collection (ce qu'on appelle un "full scan"). C'est crucial pour les performances, surtout sur les collections volumineuses, car cela transforme des opérations de recherche qui pourraient prendre plusieurs secondes en opérations de quelques millisecondes.
</li>
</ol>
<h3>Réponses aux QCM</h3>
<ol start="3">
<li>
<p>
c) <code>@Document</code>
</p>
</li>
<li>
<p>
c) Générer et exécuter automatiquement une requête pour trouver les utilisateurs par leur nom de famille.
</p>
</li>
<li>
<p>
c) Le nom de la base de données.
</p>
</li>
</ol>
</tab>
</tabs>

---

## Conclusion

**Mission accomplie !** Vous êtes parti d'un plan d'architecte et vous avez construit une application full-stack (côté
back-end) complète, de A à Z.

Votre application est maintenant :

* **Bien structurée** avec une architecture en 3 couches et des DTOs pour isoler le contrat API des entités internes.
* **Robuste** grâce à la validation (Bean Validation) et à une gestion d'erreurs centralisée (GlobalExceptionHandler).
* **Sécurisée** par un système d'authentification moderne basé sur JWT avec hashage BCrypt des mots de passe.
* **Persistante** avec une base de données NoSQL MongoDB performante, lancée via Docker Compose.

Vous avez assemblé toutes les pièces du puzzle et maîtrisez les technologies et les concepts fondamentaux pour
construire des API REST de qualité professionnelle avec Spring Boot. Le voyage ne s'arrête pas là. Vous pouvez
maintenant explorer des sujets plus avancés comme les tests d'intégration, le déploiement sur le cloud, la communication
asynchrone, etc. Mais vous avez désormais la base la plus solide qui soit pour construire n'importe quelle application.

## Questions Techniques pour l'Examen CDA

1. **Quelle est la différence entre une base de données SQL et NoSQL comme MongoDB ?**
   > * **SQL (relationnel) :** Structure les données dans des tables avec des schémas stricts (colonnes et types
       définis). Les données sont liées par des relations (clés étrangères). C'est très bon pour la consistance des
       données (ACID). Exemples : MySQL, PostgreSQL.
   > * **NoSQL (non-relationnel) :** Offre plus de flexibilité. MongoDB est "orientée document" : elle stocke les
       données dans des documents de type JSON (BSON), qui peuvent avoir des structures variées. C'est souvent plus
       performant et plus facile à faire évoluer ("scaler") horizontalement.

2. **Qu'est-ce que le mapping Objet-Relationnel (ORM) ou Objet-Document (ODM) ?**
   > C'est une technique de programmation qui permet de convertir les données entre un modèle objet (comme une classe
   Java) et un modèle de base de données (une table relationnelle ou un document NoSQL). Spring Data (avec JPA pour SQL
   ou Spring Data MongoDB pour NoSQL) est un framework qui implémente ce concept. Il permet de manipuler des objets Java
   sans avoir à écrire manuellement des requêtes SQL ou des commandes MongoDB.

3. **Expliquez le concept de "Repository" dans Spring Data.**
   > Le pattern Repository est un patron de conception qui a pour but d'abstraire la couche de persistance. Dans Spring
   Data, un Repository est une interface qui définit les opérations d'accès aux données pour une entité spécifique. En
   étendant des interfaces comme `CrudRepository` ou `MongoRepository`, le développeur obtient une implémentation
   automatique des opérations CRUD, et peut ajouter des requêtes personnalisées via les "query methods".

4. **Comment Spring Data sait-il quelle implémentation de Repository fournir (en mémoire, JPA, MongoDB) ?**
   > C'est la magie de l'autoconfiguration de Spring Boot. Il scanne le classpath. S'il trouve les dépendances de Spring
   Data MongoDB, il configure et génère des implémentations de type `MongoRepository`. S'il trouve les dépendances de
   Spring Data JPA et d'un driver H2, il configure une base de données en mémoire. C'est le framework qui s'adapte à ce
   que le développeur a mis dans ses dépendances.

5. **Pourquoi utilise-t-on des DTOs (Data Transfer Objects) plutôt que d'exposer directement les entités ?**
   > Les DTOs permettent de **découpler** le contrat de l'API de la structure interne de la base de données. Cela offre plusieurs avantages : on contrôle précisément quels champs sont visibles par le client (sécurité), on peut faire évoluer le modèle interne sans casser l'API existante (maintenabilité), et on peut avoir des DTOs différents pour des opérations différentes (ex: `CreateTaskDTO` sans l'ID pour la création, `TaskDTO` avec l'ID pour la lecture). C'est une bonne pratique dans toute API REST professionnelle.

## Suggestions de Projets pour Pratiquer

1. **API "Blog" avec Persistance (Intermédiaire)**
    * **Description :** Reprenez le projet de conception de l'API de Blog. Implémentez-le entièrement (sécurité,
      validation, DTOs, etc.) en utilisant MongoDB pour la persistance. Créez les entités `User`, `Post`, et `Comment`.
    * **Piste Technique :** Un `Post` aura un `authorId`. Un `Comment` aura un `postId` et un `authorId`. Implémentez
      des query methods comme `findByAuthorId(String authorId)` dans le `PostRepository`.

2. **API "E-commerce" Simplifiée (Avancé)**
    * **Description :** Implémentez le back-end pour un petit site e-commerce avec les entités `User`, `Product`, et
      `Order`.
    * **Piste Technique :** C'est un projet plus complexe. Un document `Order` dans MongoDB pourrait contenir une liste
      embarquée des produits commandés (prix, quantité, etc.). Cela montre la puissance du modèle de document. Mettez en
      place la sécurité pour que les utilisateurs ne puissent voir que leurs propres commandes. Explorez l'utilisation
      de `MongoTemplate` pour des requêtes plus complexes (agrégations), par exemple pour calculer le chiffre d'affaires
      total.