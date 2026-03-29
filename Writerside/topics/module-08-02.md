# Auditing Automatique et Requêtes Personnalisées

## Introduction

Votre modèle de données est maintenant riche et les tâches sont
isolées par utilisateur. Mais deux questions se posent encore : comment
savoir *quand* une tâche a été créée ou modifiée ? Et comment écrire
des requêtes plus complexes que ce que les query methods permettent ?

Imaginez un entrepôt logistique. Chaque colis qui entre ou qui est
déplacé reçoit automatiquement un tampon dateur, sans que l'opérateur
ait besoin d'y penser. Et quand un manager veut chercher « tous les
colis fragiles OU les colis de plus de 20 kg arrivés cette semaine »,
il ne va pas parcourir les étagères une par une -- il utilise le
système de recherche avancé de l'entrepôt. C'est exactement ce que
nous allons mettre en place : un système de datation automatique
(l'auditing) et un moteur de requêtes puissant (l'annotation
`@Query`).

## Spring Data Auditing : traçabilité automatique des dates

Avez-vous déjà oublié de dater un document important ? Dans une
application professionnelle, on veut toujours savoir **quand** un
enregistrement a été créé et **quand** il a été modifié pour la
dernière fois. On pourrait le faire manuellement en ajoutant
`LocalDateTime.now()` avant chaque appel à `save()`, mais c'est
fastidieux, source d'oublis, et dispersé dans tout le code.

Spring Data offre un mécanisme d'**auditing** qui résout ce problème
de manière élégante : deux annotations, et tout est automatique.

L'activation se fait en deux étapes simples :

**Étape 1 -- Activer l'auditing dans la classe principale :**

```java
@SpringBootApplication
@EnableMongoAuditing // Active l'auditing
public class DoItNowApplication {
    public static void main(String[] args) {
        SpringApplication.run(
            DoItNowApplication.class, args);
    }
}
```

**Étape 2 -- Ajouter les champs dans `Task.java` :**

```java
@Data
@Document(collection = "tasks")
public class Task {

    // ... champs existants ...

    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

C'est tout. Spring Data va maintenant remplir `createdAt`
automatiquement lors du premier `save()`, et mettre à jour `updatedAt`
automatiquement à chaque `save()` suivant.

```plantuml
@startuml
skinparam defaultTextAlignment center

participant "TaskService" as S
participant "Spring\nAuditing" as A
participant "MongoRepository" as R
database "MongoDB" as DB

== Création d'une tâche ==
S -> R : save(task)
R -> A : Intercepte le save
note right of A : createdAt = now()\nupdatedAt = now()
A -> R : task enrichi
R -> DB : insert

== Modification d'une tâche ==
S -> R : save(existingTask)
R -> A : Intercepte le save
note right of A : createdAt = inchangé\nupdatedAt = now()
A -> R : task enrichi
R -> DB : update

@enduml
```

<warning>
Les champs <code>createdAt</code> et <code>updatedAt</code> ne
doivent <strong>pas</strong> apparaître dans le corps de requête envoyé
par le client. Ils sont gérés entièrement côté serveur. Assurez-vous
que le client ne peut pas les écraser lors de la mise à jour. Dans
notre <code>updateTask()</code>, nous copions champ par champ les
valeurs modifiables, ce qui protège naturellement ces champs.
</warning>

Vous pouvez aussi ajouter `@CreatedDate` dans le modèle `User` pour
savoir quand chaque compte a été créé :

```java
@Data
@Document(collection = "users")
public class User implements UserDetails {

    @Id
    private String id;

    @Indexed(unique = true)
    private String email;

    private String password;

    @CreatedDate
    private LocalDateTime createdAt;

    // ... méthodes UserDetails ...
}
```

#### Exercice 3

Activez l'auditing automatique dans votre application.

**Consignes :**

1. Activez `@EnableMongoAuditing` sur votre classe principale.
2. Ajoutez `@CreatedDate` et `@LastModifiedDate` dans `Task`.
3. Ajoutez `@CreatedDate` dans `User`.
4. Testez : créez une tâche et vérifiez dans MongoDB Compass que
   `createdAt` et `updatedAt` sont remplis. Modifiez cette tâche et
   vérifiez que `updatedAt` a changé mais pas `createdAt`.

##### Correction exercice 3 {collapsible="true"}

**`DoItNowApplication.java` :**

```java
package com.example.doitnow;

import org.springframework.boot.SpringApplication;
import org.springframework.boot
    .autoconfigure.SpringBootApplication;
import org.springframework.data.mongodb.config
    .EnableMongoAuditing;

@SpringBootApplication
@EnableMongoAuditing
public class DoItNowApplication {
    public static void main(String[] args) {
        SpringApplication.run(
            DoItNowApplication.class, args);
    }
}
```

**Champs ajoutés dans `Task.java` :**

```java
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation
    .LastModifiedDate;
import java.time.LocalDateTime;

// Dans la classe Task :
@CreatedDate
private LocalDateTime createdAt;

@LastModifiedDate
private LocalDateTime updatedAt;
```

**Champ ajouté dans `User.java` :**

```java
@CreatedDate
private LocalDateTime createdAt;
```

**Vérification :** après création d'une tâche, le document dans
MongoDB Compass doit contenir les champs `createdAt` et `updatedAt`
avec la même valeur. Après modification, `updatedAt` doit avoir une
valeur plus récente que `createdAt`.

---

## Requêtes `@Query` personnalisées

Avez-vous déjà essayé de formuler une demande très précise dans un
moteur de recherche basique ? Par exemple « les articles publiés cette
semaine qui parlent de finance OU de technologie ». Les query methods
de Spring Data, aussi pratiques soient-elles, atteignent leurs limites
quand la logique devient complexe. Imaginez la query method pour
chercher les tâches d'un utilisateur dont le titre **ou** la
description contient un mot-clé :

```java
// Illisible et difficile à maintenir !
List<Task>
findByUserIdAndTitleContainingIgnoreCaseOrUserIdAndDescriptionContainingIgnoreCase(
    String userId1, String keyword1,
    String userId2, String keyword2);
```

L'annotation `@Query` résout ce problème en vous permettant d'écrire
directement des requêtes MongoDB en JSON. C'est plus clair, plus
puissant, et plus lisible.

La syntaxe est simple : la chaîne JSON représente une requête
MongoDB, et les paramètres de la méthode sont référencés par leur
position : `?0` pour le premier, `?1` pour le deuxième, etc.

```java
public interface TaskRepository
        extends MongoRepository<Task, String> {

    // ... query methods existantes ...

    // Tâches en retard pour un utilisateur
    @Query("{ 'userId': ?0, 'completed': false, "
         + "'dueDate': { $lte: ?1 } }")
    List<Task> findOverdueTasks(
        String userId, LocalDate now
    );

    // Recherche sur titre ET description
    @Query("{ 'userId': ?0, $or: [ "
         + "{ 'title': "
         + "{ $regex: ?1, $options: 'i' } }, "
         + "{ 'description': "
         + "{ $regex: ?1, $options: 'i' } } "
         + "] }")
    List<Task> searchTasks(
        String userId, String keyword
    );

    // Tâches triées par date d'échéance
    @Query(value = "{ 'userId': ?0, "
         + "'priority': ?1 }",
         sort = "{ 'dueDate': 1 }")
    List<Task> findByUserIdAndPrioritySorted(
        String userId, String priority
    );
}
```

Voici l'équivalent de ces requêtes dans le shell MongoDB, pour bien
comprendre ce que Spring Data génère :

```javascript
// findOverdueTasks
db.tasks.find({
    userId: "664a1b2c...",
    completed: false,
    dueDate: { $lte: ISODate("2025-06-15") }
})

// searchTasks
db.tasks.find({
    userId: "664a1b2c...",
    $or: [
        { title: {
            $regex: "rapport", $options: "i"
        }},
        { description: {
            $regex: "rapport", $options: "i"
        }}
    ]
})
```

Pour vous aider à choisir le bon outil, voici un tableau récapitulatif
des trois approches de requêtage :

| Outil | Cas d'usage | Exemple |
|---|---|---|
| Query method | Requêtes simples, 1-2 conditions | `findByUserId(String id)` |
| `@Query` | Requêtes complexes avec `$or`, `$regex` | Recherche full-text |
| `MongoTemplate` | Agrégations, requêtes dynamiques | Statistiques |

#### Exercice 4

Implémentez la recherche full-text dans votre application.

**Consignes :**

1. Ajoutez la méthode `searchTasks` avec `@Query` dans
   `TaskRepository`.
2. Ajoutez une méthode correspondante dans `TaskService`.
3. Créez l'endpoint `GET /api/tasks/search?q=rapport` dans
   `TaskController`.
4. Testez : créez plusieurs tâches avec des mots-clés dans le titre
   ou la description, puis vérifiez que la recherche retourne les bons
   résultats (insensible à la casse).

##### Correction exercice 4 {collapsible="true"}

**Dans `TaskRepository.java` :**

```java
@Query("{ 'userId': ?0, $or: [ "
     + "{ 'title': "
     + "{ $regex: ?1, $options: 'i' } }, "
     + "{ 'description': "
     + "{ $regex: ?1, $options: 'i' } } "
     + "] }")
List<Task> searchTasks(
    String userId, String keyword
);
```

**Dans `TaskService.java` :**

```java
public List<Task> searchTasks(String keyword) {
    return taskRepository.searchTasks(
        getCurrentUserId(), keyword);
}
```

**Dans `TaskController.java` :**

```java
@GetMapping("/search")
public ResponseEntity<List<Task>> searchTasks(
        @RequestParam String q) {
    return ResponseEntity.ok(
        taskService.searchTasks(q));
}
```

**Test avec Postman :**

1. Créez une tâche avec le titre « Rédiger le rapport Q3 »
2. Créez une tâche avec la description « Rapport de ventes mensuel »
3. `GET /api/tasks/search?q=rapport` doit retourner les deux tâches
4. `GET /api/tasks/search?q=RAPPORT` doit aussi retourner les deux
   tâches (insensible à la casse grâce à `$options: 'i'`)

## Exercice final

Vous êtes développeur dans une agence web. Votre chef de projet vous
demande d'ajouter un système de traçabilité complet sur l'application
de gestion de tâches : chaque tâche doit afficher sa date de création
et sa dernière modification, et les utilisateurs doivent pouvoir
rechercher dans le titre et la description de leurs tâches.

**Consignes :**

1. Activez l'auditing et ajoutez les champs de date dans `Task` et
   `User`.
2. Implémentez la recherche full-text avec `@Query` sur le titre et
   la description.
3. Créez l'endpoint de recherche `GET /api/tasks/search?q=xxx`.
4. Vérifiez que l'auditing fonctionne correctement en créant et en
   modifiant des tâches, puis en inspectant les dates dans MongoDB
   Compass.
5. Vérifiez que la recherche est bien filtrée par utilisateur (un
   utilisateur ne trouve pas les tâches d'un autre même si le
   mot-clé correspond).

### Correction exercice final {collapsible="true"}

Cet exercice combine les exercices 3 et 4. Les fichiers à modifier
sont :

* `DoItNowApplication.java` : ajout de `@EnableMongoAuditing`
* `model/Task.java` : ajout de `createdAt` et `updatedAt`
* `model/User.java` : ajout de `createdAt`
* `repository/TaskRepository.java` : ajout de `searchTasks` avec
  `@Query`
* `service/TaskService.java` : ajout de la méthode `searchTasks`
* `controller/TaskController.java` : ajout de l'endpoint
  `GET /api/tasks/search`

Reportez-vous aux corrections des exercices 3 et 4 pour le code
complet de chaque fichier.

**Points de vérification :**

* Créer une tâche : `createdAt` et `updatedAt` sont identiques.
* Modifier cette tâche : `updatedAt` est plus récent, `createdAt`
  reste inchangé.
* Rechercher « rapport » avec Alice : ne retourne que les tâches
  d'Alice contenant ce mot.
* Rechercher « rapport » avec Bob : ne retourne que les tâches de Bob,
  même si Alice en a aussi.

## Conclusion de la partie

Dans cette partie, vous avez découvert deux fonctionnalités essentielles
pour une application de production. L'auditing automatique avec
`@CreatedDate` et `@LastModifiedDate` vous libère de la gestion
manuelle des dates et garantit une traçabilité fiable. L'annotation
`@Query` vous permet d'écrire des requêtes MongoDB complexes
(conditions `$or`, expressions régulières `$regex`, comparaisons)
de manière lisible, quand les query methods atteignent leurs limites.
Votre application dispose maintenant d'une traçabilité professionnelle
et d'un moteur de recherche avancé.
