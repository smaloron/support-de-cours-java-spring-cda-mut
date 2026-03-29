# Pagination, Tri et Tableau de Bord Statistique

## Introduction

Votre application retourne maintenant des données enrichies, filtrées
par utilisateur, avec des dates de traçabilité et un moteur de
recherche. Mais elle a encore un défaut invisible qui deviendrait
catastrophique en production : tous les endpoints retournent des listes
brutes, sans limite de taille.

Imaginez une bibliothèque. Vous demandez au bibliothécaire « Montrez-
moi vos livres de cuisine ». Au lieu de vous les montrer par étagère
de 10, il déverse les 500 livres d'un coup sur votre table. C'est
exactement ce que fait notre API si un utilisateur a 50 000 tâches :
elle retourne un JSON de plusieurs mégaoctets, lent à transmettre,
coûteux en mémoire, et inutilisable côté client. La pagination résout
ce problème, et `MongoTemplate` nous ouvrira la porte des agrégations
pour construire un tableau de bord statistique.

## Pagination et tri avec Spring Data

Avez-vous déjà navigué sur un site e-commerce avec des milliers de
produits ? Vous ne les voyez jamais tous d'un coup : ils sont affichés
par pages de 20 ou 50, avec la possibilité de trier par prix, par
popularité ou par date. C'est exactement le mécanisme de pagination
que nous allons implémenter.

Spring Data fournit trois éléments clés pour la pagination :

* **`Pageable`** : un objet qui décrit la page demandée (numéro de
  page, taille, critère de tri).
* **`PageRequest`** : une implémentation concrète de `Pageable` qu'on
  crée facilement dans le code.
* **`Page<T>`** : le résultat paginé, qui contient à la fois les
  données et les métadonnées de pagination.

Voici la structure d'une réponse `Page<T>` :

```json
{
  "content": [],
  "totalElements": 47,
  "totalPages": 5,
  "number": 0,
  "size": 10,
  "first": true,
  "last": false
}
```

Le champ `content` contient les tâches de la page demandée.
`totalElements` indique le nombre total de tâches, `totalPages` le
nombre de pages, et `number` le numéro de la page actuelle (indexé à
partir de 0). Le client dispose ainsi de toutes les informations pour
afficher une barre de navigation.

#### Exemple pratique : paginer les tâches {id="exemple-pratique-pagination"}

**Modification de `TaskRepository.java` :**

Il suffit d'ajouter un paramètre `Pageable` aux méthodes existantes
et de changer le type de retour en `Page<Task>` :

```java
public interface TaskRepository
        extends MongoRepository<Task, String> {

    // Version paginée de findByUserId
    Page<Task> findByUserId(
        String userId, Pageable pageable
    );

    // Version paginée de la recherche
    @Query("{ 'userId': ?0, $or: [ "
         + "{ 'title': "
         + "{ $regex: ?1, $options: 'i' } }, "
         + "{ 'description': "
         + "{ $regex: ?1, $options: 'i' } } "
         + "] }")
    Page<Task> searchTasks(
        String userId,
        String keyword,
        Pageable pageable
    );

    // Les versions non paginées restent
    // disponibles pour d'autres usages
    List<Task> findByUserId(String userId);

    Optional<Task> findByIdAndUserId(
        String id, String userId
    );
}
```

<note>
Spring Data permet d'avoir les deux versions d'une même méthode
(avec et sans <code>Pageable</code>). Il distingue les signatures
grâce aux paramètres. Vous pouvez donc garder les versions
<code>List</code> pour les cas où la pagination n'est pas nécessaire.
</note>

**Modification de `TaskService.java` :**

```java
public Page<Task> getAllTasks(
        int page, int size,
        String sortBy, String direction) {
    Sort sort = direction.equalsIgnoreCase("desc")
            ? Sort.by(sortBy).descending()
            : Sort.by(sortBy).ascending();
    Pageable pageable =
        PageRequest.of(page, size, sort);
    return taskRepository.findByUserId(
        getCurrentUserId(), pageable);
}

public Page<Task> searchTasks(
        String keyword, int page, int size) {
    Pageable pageable = PageRequest.of(
        page, size,
        Sort.by("createdAt").descending());
    return taskRepository.searchTasks(
        getCurrentUserId(), keyword, pageable);
}
```

La classe `Sort` permet de définir le critère de tri. On peut trier
par n'importe quel champ du document (`createdAt`, `dueDate`,
`priority`, `title`, etc.) en ordre croissant ou décroissant.

**Modification de `TaskController.java` :**

```java
@GetMapping
public Page<Task> getTasks(
        @RequestParam(defaultValue = "0")
            int page,
        @RequestParam(defaultValue = "10")
            int size,
        @RequestParam(defaultValue = "createdAt")
            String sortBy,
        @RequestParam(defaultValue = "desc")
            String direction) {
    return taskService.getAllTasks(
        page, size, sortBy, direction);
}

@GetMapping("/search")
public Page<Task> searchTasks(
        @RequestParam String q,
        @RequestParam(defaultValue = "0")
            int page,
        @RequestParam(defaultValue = "10")
            int size) {
    return taskService.searchTasks(
        q, page, size);
}
```

Les valeurs par défaut (`defaultValue`) garantissent que l'endpoint
fonctionne même si le client n'envoie pas tous les paramètres. Par
défaut, on retourne la première page de 10 éléments, triée par date
de création décroissante (les plus récentes d'abord).

Voici quelques exemples de requêtes avec Postman :

* `GET /api/tasks?page=0&size=5` : les 5 premières tâches.
* `GET /api/tasks?page=1&size=5` : les tâches 6 à 10.
* `GET /api/tasks?page=0&size=5&sortBy=dueDate&direction=asc` : les 5
  premières, triées par échéance croissante.
* `GET /api/tasks/search?q=rapport&page=0&size=10` : recherche paginée
  sur le mot « rapport ».

```plantuml
@startuml
skinparam defaultTextAlignment center

actor Client
participant "TaskController" as C
participant "TaskService" as S
participant "TaskRepository" as R
database "MongoDB" as DB

Client -> C : GET /api/tasks?page=1&size=5
C -> S : getAllTasks(1, 5, "createdAt", "desc")
S -> S : Crée PageRequest(1, 5, Sort.desc)
S -> R : findByUserId(userId, pageable)
R -> DB : db.tasks.find({userId: "..."}).skip(5).limit(5)
DB --> R : 5 documents
R --> S : Page<Task>
note right of S : Page contient :\n- content (5 tâches)\n- totalElements: 47\n- totalPages: 10\n- number: 1
S --> C : Page<Task>
C --> Client : 200 OK + JSON paginé

@enduml
```

#### Exercice 5

Paginéz toutes les listes de votre application.

**Consignes :**

1. Modifiez `TaskRepository` pour ajouter des versions paginées de
   `findByUserId` et `searchTasks`.
2. Modifiez `TaskService` pour accepter les paramètres de pagination
   (`page`, `size`, `sortBy`, `direction`).
3. Modifiez `TaskController` pour exposer les paramètres `page`,
   `size`, `sortBy` et `direction` avec des valeurs par défaut.
4. Testez avec Postman en créant au moins 15 tâches, puis en naviguant
   entre les pages.

##### Correction exercice 5 {collapsible="true"}

Reportez-vous aux exemples pratiques ci-dessus pour le code complet.
Les points clés de la correction sont :

* Ajout de `Page<Task> findByUserId(String userId, Pageable pageable)`
  dans le repository.
* Construction du `Pageable` via `PageRequest.of(page, size, sort)`
  dans le service.
* Exposition des paramètres `page`, `size`, `sortBy` et `direction`
  avec `@RequestParam(defaultValue = ...)` dans le controller.

**Vérification :** avec 15 tâches et `size=5`, vous devez obtenir
3 pages (`totalPages: 3`). La page 0 contient les 5 premières, la
page 2 les 5 dernières. Le champ `last` doit être `true` sur la
page 2.

---

## `MongoTemplate` et agrégations : le tableau de bord

Les query methods et `@Query` couvrent la majorité des besoins de
lecture. Mais comment calculer des statistiques agrégées, comme le
nombre de tâches par priorité ou le taux de complétion ? C'est le
territoire de `MongoTemplate` et du **pipeline d'agrégation** de
MongoDB.

Si `MongoRepository` est un robot de cuisine avec des boutons
pré-programmés (mixer, pétrir, hacher), `MongoTemplate` est un couteau
de chef : il demande plus de maîtrise, mais il peut tout faire.

Le pipeline d'agrégation de MongoDB fonctionne comme une chaîne de
montage en trois étapes :

1. **`match`** : filtrer les documents (équivalent d'un `WHERE` en
   SQL).
2. **`group`** : regrouper les documents par un critère et calculer des
   valeurs agrégées (équivalent d'un `GROUP BY`).
3. **`project`** : reformater le résultat (équivalent d'un `SELECT`).

```plantuml
@startuml
skinparam defaultTextAlignment center

rectangle "Collection tasks\n(tous les documents)" as Input

rectangle "**match**\nfiltre: userId = \"user001\"" as Match
rectangle "**group**\npar: priority\ncalcul: count" as Group
rectangle "**project**\nrésultat: {priority, count}" as Project
rectangle "Résultat\n[\n  {HIGH: 3},\n  {MEDIUM: 6},\n  {LOW: 2}\n]" as Output

Input --> Match
Match --> Group
Group --> Project
Project --> Output

@enduml
```

#### Exemple pratique : construire le tableau de bord {id="exemple-pratique-tableau-de-bord"}

Commençons par créer le DTO qui portera les statistiques :

```java
package com.example.doitnow.dto;

import lombok.Data;
import java.util.Map;

@Data
public class TaskStats {
    private long total;
    private long completed;
    private long pending;
    private long overdue;
    private double completionRate;
    private Map<String, Long> tasksByPriority;
}
```

Puis créons le service qui calcule ces statistiques avec
`MongoTemplate` :

```java
package com.example.doitnow.service;

import com.example.doitnow.dto.TaskStats;
import com.example.doitnow.model.Task;
import org.springframework.data.mongodb.core
    .MongoTemplate;
import org.springframework.data.mongodb.core
    .aggregation.*;
import org.springframework.data.mongodb.core.query
    .Criteria;
import org.springframework.data.mongodb.core.query
    .Query;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.HashMap;
import java.util.Map;

@Service
public class TaskStatsService {

    private final MongoTemplate mongoTemplate;

    public TaskStatsService(
            MongoTemplate mongoTemplate) {
        this.mongoTemplate = mongoTemplate;
    }

    public TaskStats getStatsForUser(String userId) {
        TaskStats stats = new TaskStats();

        // Compter le total
        Query baseQuery = new Query(
            Criteria.where("userId").is(userId));
        long total = mongoTemplate
            .count(baseQuery, Task.class);
        stats.setTotal(total);

        // Compter les tâches complétées
        Query completedQuery = new Query(
            Criteria.where("userId").is(userId)
                .and("completed").is(true));
        long completed = mongoTemplate
            .count(completedQuery, Task.class);
        stats.setCompleted(completed);
        stats.setPending(total - completed);

        // Compter les tâches en retard
        Query overdueQuery = new Query(
            Criteria.where("userId").is(userId)
                .and("completed").is(false)
                .and("dueDate")
                .lt(LocalDate.now()));
        stats.setOverdue(mongoTemplate
            .count(overdueQuery, Task.class));

        // Taux de complétion
        stats.setCompletionRate(total > 0
            ? Math.round(
                (double) completed / total
                * 10000.0) / 100.0
            : 0);

        // Agrégation : répartition par priorité
        Aggregation aggByPriority =
            Aggregation.newAggregation(
                Aggregation.match(
                    Criteria.where("userId")
                        .is(userId)),
                Aggregation.group("priority")
                    .count().as("count"),
                Aggregation.project("count")
                    .and("_id").as("priority")
            );

        AggregationResults<org.bson.Document>
            results = mongoTemplate.aggregate(
                aggByPriority,
                "tasks",
                org.bson.Document.class);

        Map<String, Long> tasksByPriority =
            new HashMap<>();
        for (org.bson.Document doc
                : results.getMappedResults()) {
            tasksByPriority.put(
                doc.getString("priority"),
                doc.get("count", Number.class)
                    .longValue());
        }
        stats.setTasksByPriority(tasksByPriority);

        return stats;
    }
}
```

Enfin, ajoutons l'endpoint dans le controller. Comme le controller a
besoin d'accéder au `userId`, nous extrayons la méthode utilitaire :

```java
@RestController
@RequestMapping("/api/tasks")
public class TaskController {

    private final TaskService taskService;
    private final TaskStatsService taskStatsService;

    public TaskController(
            TaskService taskService,
            TaskStatsService taskStatsService) {
        this.taskService = taskService;
        this.taskStatsService = taskStatsService;
    }

    // ... autres endpoints ...

    @GetMapping("/stats")
    public TaskStats getStats() {
        Authentication auth = SecurityContextHolder
            .getContext().getAuthentication();
        User user = (User) auth.getPrincipal();
        return taskStatsService
            .getStatsForUser(user.getId());
    }
}
```

La réponse JSON ressemblera à ceci :

```json
{
  "total": 12,
  "completed": 5,
  "pending": 7,
  "overdue": 2,
  "completionRate": 41.67,
  "tasksByPriority": {
    "HIGH": 3,
    "MEDIUM": 6,
    "LOW": 2,
    "URGENT": 1
  }
}
```

#### Exercice 6

Construisez le tableau de bord statistique de votre application.

**Consignes :**

1. Créez la classe `TaskStats` (DTO) dans le package `dto`.
2. Créez `TaskStatsService` en utilisant `MongoTemplate` pour calculer
   les statistiques : total, complétées, en attente, en retard, taux
   de complétion et répartition par priorité.
3. Ajoutez l'endpoint `GET /api/tasks/stats` dans `TaskController`.
4. Testez : créez des tâches variées (différentes priorités, certaines
   complétées, certaines en retard) et vérifiez que les statistiques
   sont correctes.

##### Correction exercice 6 {collapsible="true"}

Reportez-vous au code complet de l'exemple pratique ci-dessus. Les
points clés sont :

* Le DTO `TaskStats` centralise toutes les statistiques dans un objet
  simple.
* `MongoTemplate.count()` permet de compter les documents correspondant
  à un critère.
* `Aggregation.newAggregation()` construit le pipeline d'agrégation
  avec les étapes `match`, `group` et `project`.
* Le résultat de l'agrégation est un `AggregationResults<Document>`
  qu'on parcourt pour construire la `Map<String, Long>`.

**Vérification :** avec 8 tâches dont 3 `HIGH`, 3 `MEDIUM`, 1 `LOW`
et 1 `URGENT`, l'agrégation doit retourner exactement ces valeurs
dans `tasksByPriority`. Le `completionRate` doit correspondre au
pourcentage arrondi à deux décimales.

## Exercice final

Le directeur technique de votre entreprise vous demande de préparer
une démonstration de l'API DoItNow pour un client potentiel. Il veut
que l'API soit capable de paginer les résultats, de trier par
n'importe quel champ, et d'afficher un tableau de bord avec les
statistiques clés de l'utilisateur connecté. La démonstration doit
être convaincante et professionnelle.

**Consignes :**

1. Paginéz l'endpoint principal `GET /api/tasks` avec les paramètres
   `page`, `size`, `sortBy` et `direction`.
2. Paginéz l'endpoint de recherche `GET /api/tasks/search?q=xxx`.
3. Implémentez le tableau de bord `GET /api/tasks/stats` avec
   `MongoTemplate`.
4. Créez au moins 15 tâches variées pour la démonstration et montrez
   que la pagination fonctionne (navigation entre les pages), que le
   tri fonctionne (par date, par priorité), et que les statistiques
   sont correctes.

### Correction exercice final {collapsible="true"}

La correction combine les exercices 5 et 6. Les fichiers concernés
sont :

* `repository/TaskRepository.java` : ajout des versions paginées
* `service/TaskService.java` : méthodes avec paramètres de pagination
* `controller/TaskController.java` : endpoints paginés + stats
* `dto/TaskStats.java` (nouveau)
* `service/TaskStatsService.java` (nouveau)

Le code complet de chaque fichier est disponible dans les corrections
des exercices 5 et 6 ci-dessus.

**Scénario de démonstration avec Postman :**

1. Créez 15 tâches avec des priorités, tags et échéances variées.
2. `GET /api/tasks?page=0&size=5` : vérifiez `totalElements: 15`,
   `totalPages: 3`.
3. `GET /api/tasks?page=2&size=5` : vérifiez `last: true`.
4. `GET /api/tasks?sortBy=priority&direction=asc` : vérifiez l'ordre.
5. `GET /api/tasks/stats` : vérifiez que le total correspond et que
   la répartition par priorité est exacte.

## Conclusion de la partie

Dans cette partie, vous avez transformé votre API en une solution
professionnelle capable de gérer de grands volumes de données. La
pagination avec `Pageable` et `Page<T>` garantit que chaque réponse a
une taille prévisible et maîtrisée. Le tri avec `Sort` permet au
client de naviguer dans les données selon ses besoins. Et le tableau
de bord construit avec `MongoTemplate` et le pipeline d'agrégation
de MongoDB offre des statistiques calculées directement par la base de
données, ce qui est bien plus performant que de charger tous les
documents en mémoire pour les compter côté Java.
