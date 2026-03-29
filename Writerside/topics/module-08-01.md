# Propriété des Tâches et Enrichissement du Modèle

## Introduction

Votre application DoItNow a un défaut majeur : toutes les tâches sont
visibles par tout le monde. N'importe quel utilisateur authentifié peut
voir, modifier ou supprimer les tâches de n'importe qui d'autre. C'est
un problème de sécurité fondamental que nous allons résoudre dans cette
partie.

Imaginez un casier dans une école. Ce n'est pas parce que vous avez un
badge d'accès au bâtiment que vous devez pouvoir ouvrir le casier de
tout le monde. Chaque casier doit être lié à son propriétaire, et seul
ce propriétaire peut y accéder. C'est exactement le même principe pour
nos tâches : avoir un token JWT valide (le badge) ne suffit pas, il
faut aussi vérifier que la tâche appartient bien à l'utilisateur
connecté.

Nous allons aussi enrichir notre modèle de données avec des priorités,
des tags et des dates d'échéance, en exploitant la flexibilité du
modèle NoSQL de MongoDB. C'est l'occasion de découvrir les
**documents embarqués**, l'une des forces majeures de MongoDB.

## Les relations dans un monde NoSQL

Avez-vous déjà essayé de ranger les affaires de toute une famille dans
un seul placard sans étiquettes ? C'est exactement ce que fait notre
application actuellement : toutes les tâches sont dans la même
collection, sans aucune indication de propriété.

En SQL, on créerait une clé étrangère entre les tables `tasks` et
`users`. En MongoDB, l'approche est différente et plus souple : on
stocke simplement une **référence**, c'est-à-dire l'identifiant de
l'utilisateur directement dans le document de la tâche. Ce n'est pas
une contrainte vérifiée par la base de données (comme une clé
étrangère en SQL), c'est une convention que notre code applicatif doit
respecter.

Il existe une règle du pouce pour choisir entre deux stratégies de
modélisation en NoSQL :

* **Référencer** (stocker un ID) : quand l'objet lié a son propre
  cycle de vie, est partagé entre plusieurs documents, ou peut devenir
  volumineux. C'est le cas d'un `User` référencé par une `Task` -- un
  utilisateur existe indépendamment de ses tâches.
* **Embarquer** (stocker l'objet entier à l'intérieur) : quand les
  données sont un détail du document parent, toujours lues ensemble,
  et n'ont pas de sens isolément. Nous verrons cela dans la suite de
  cette partie.

```plantuml
@startuml
skinparam defaultTextAlignment center

package "Stratégie : Référencer" {
  rectangle "Document Task" as T1 {
    rectangle "id: \"abc123\"" as T1a
    rectangle "title: \"Rapport Q3\"" as T1b
    rectangle "userId: \"user001\"" as T1c #LightBlue
  }
  rectangle "Document User" as U1 {
    rectangle "id: \"user001\"" as U1a #LightBlue
    rectangle "email: \"alice@mail.com\"" as U1b
  }
  T1c ..> U1a : référence par ID
}

package "Stratégie : Embarquer" {
  rectangle "Document Task" as T2 {
    rectangle "id: \"abc456\"" as T2a
    rectangle "title: \"Réunion client\"" as T2b
    rectangle "metadata: {" as T2c
    rectangle "  priority: HIGH" as T2d
    rectangle "  tags: [\"client\"]" as T2e
    rectangle "}" as T2f
  }
}

@enduml
```

#### Exemple pratique : ajouter le userId dans Task {id="exemple-pratique-userid"}

La modification est simple : il suffit d'ajouter un champ `userId`
dans notre entité `Task` et de créer un index dessus pour accélérer
les requêtes de filtrage. Voici le modèle `Task` mis à jour :

```java
@Data
@Document(collection = "tasks")
public class Task {

    @Id
    private String id;

    @Indexed
    private String title;

    private String description;

    private boolean completed;

    @Indexed // Accélère le filtrage par utilisateur
    private String userId;
}
```

Côté repository, nous ajoutons deux query methods essentielles :

```java
public interface TaskRepository
        extends MongoRepository<Task, String> {

    List<Task> findByUserId(String userId);

    Optional<Task> findByIdAndUserId(
        String id, String userId
    );

    List<Task> findByCompleted(boolean completed);

    List<Task> findByTitleContainingIgnoreCase(
        String keyword
    );
}
```

La méthode `findByIdAndUserId` est particulièrement importante :
elle permet de vérifier en une seule requête que la tâche existe
**et** qu'elle appartient à l'utilisateur. C'est plus efficace et
plus sûr que de faire deux requêtes séparées.

#### Exemple pratique : filtrer dans le service {id="exemple-pratique-filtrage-service"}

Le filtrage se fait dans la couche **Service** et non dans le
Controller. Pourquoi ? Parce que « un utilisateur ne doit accéder
qu'à ses propres données » est une **règle métier**, pas une
préoccupation HTTP. Si demain vous exposez ces données via un autre
canal (WebSocket, batch, etc.), la règle sera toujours appliquée.

Voici comment récupérer l'identifiant de l'utilisateur connecté
depuis le contexte de sécurité Spring :

```java
@Service
public class TaskService {

    private final TaskRepository taskRepository;

    public TaskService(
            TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }

    // Récupère l'ID depuis le token JWT
    private String getCurrentUserId() {
        Authentication auth = SecurityContextHolder
                .getContext().getAuthentication();
        User user = (User) auth.getPrincipal();
        return user.getId();
    }

    public List<Task> getAllTasks() {
        return taskRepository
                .findByUserId(getCurrentUserId());
    }

    public Task getTaskById(String id) {
        return taskRepository
                .findByIdAndUserId(id, getCurrentUserId())
                .orElseThrow(() ->
                    new ResourceNotFoundException(
                        "Tâche introuvable : " + id));
    }

    public Task createTask(Task task) {
        // Injection automatique du propriétaire
        task.setUserId(getCurrentUserId());
        return taskRepository.save(task);
    }

    public Task updateTask(
            String id, Task updatedTask) {
        // getTaskById vérifie déjà l'appartenance
        Task existing = getTaskById(id);
        existing.setTitle(updatedTask.getTitle());
        existing.setDescription(
                updatedTask.getDescription());
        existing.setCompleted(
                updatedTask.isCompleted());
        return taskRepository.save(existing);
    }

    public void deleteTask(String id) {
        // getTaskById vérifie déjà l'appartenance
        Task existing = getTaskById(id);
        taskRepository.delete(existing);
    }
}
```

```plantuml
@startuml
actor "Alice (JWT)" as Alice
participant "TaskController" as C
participant "TaskService" as S
participant "SecurityContext" as SC
participant "TaskRepository" as R
database "MongoDB" as DB

Alice -> C : GET /api/tasks
C -> S : getAllTasks()
S -> SC : getCurrentUserId()
SC --> S : "user001" (extrait du JWT)
S -> R : findByUserId("user001")
R -> DB : db.tasks.find({userId: "user001"})
DB --> R : [tâches d'Alice uniquement]
R --> S : List<Task>
S --> C : List<Task>
C --> Alice : 200 OK + tâches d'Alice

@enduml
```

Remarquez que le Controller n'a pas besoin de changer : c'est le
Service qui gère l'isolation. Le Controller continue d'appeler
`taskService.getAllTasks()` comme avant.

#### Exercice 1

Modifiez votre application pour que chaque tâche soit liée à
l'utilisateur qui l'a créée. Toutes les opérations CRUD doivent être
filtrées par l'utilisateur authentifié.

**Consignes :**

1. Ajoutez le champ `userId` (indexé) dans `Task`.
2. Ajoutez les query methods `findByUserId` et `findByIdAndUserId`
   dans `TaskRepository`.
3. Modifiez `TaskService` pour injecter automatiquement le `userId` à
   la création et filtrer par `userId` sur toutes les opérations.
4. Testez avec Postman : créez deux utilisateurs (Alice et Bob), créez
   des tâches avec chaque utilisateur, puis vérifiez qu'Alice ne voit
   pas les tâches de Bob et inversement. Vérifiez aussi qu'Alice ne
   peut pas supprimer une tâche de Bob (même en connaissant l'ID).

##### Correction exercice 1 {collapsible="true"}

Pour résoudre cet exercice, procédez en trois étapes :

**Étape 1 -- Modifier le modèle `Task.java` :**

Ajoutez le champ `userId` avec l'annotation `@Indexed` pour
accélérer les recherches. L'index est important car chaque requête
filtrera par ce champ :

```java
@Data
@Document(collection = "tasks")
public class Task {

    @Id
    private String id;

    @Indexed
    private String title;

    private String description;

    private boolean completed;

    @Indexed
    private String userId;
}
```

**Étape 2 -- Modifier `TaskRepository.java` :**

```java
public interface TaskRepository
        extends MongoRepository<Task, String> {

    List<Task> findByUserId(String userId);

    Optional<Task> findByIdAndUserId(
        String id, String userId
    );

    List<Task> findByCompleted(boolean completed);

    List<Task> findByTitleContainingIgnoreCase(
        String keyword
    );
}
```

**Étape 3 -- Modifier `TaskService.java` :**

Reportez-vous au code complet présenté dans l'exemple pratique
ci-dessus. Les points clés sont : la méthode `getCurrentUserId()` qui
extrait l'identifiant depuis le `SecurityContextHolder`, l'injection
automatique du `userId` dans `createTask()`, et l'utilisation de
`findByIdAndUserId` dans `getTaskById()` pour garantir l'isolation.

**Vérification avec Postman :**

1. `POST /api/auth/register` avec `alice@test.com`
2. `POST /api/auth/register` avec `bob@test.com`
3. `POST /api/auth/login` avec Alice, récupérez le token
4. `POST /api/tasks` avec le token d'Alice : créez une tâche
5. `POST /api/auth/login` avec Bob, récupérez le token
6. `GET /api/tasks` avec le token de Bob : la liste doit être vide
7. `DELETE /api/tasks/{id-tache-alice}` avec le token de Bob : doit
   retourner 404

---

## Documents embarqués et enrichissement du modèle

Avez-vous déjà ouvert un colis bien emballé où tout est parfaitement
rangé à l'intérieur : le produit, la notice, les accessoires ? C'est
le principe d'un document embarqué dans MongoDB. Au lieu de stocker
la notice dans un tiroir séparé, elle est directement dans le colis.
Quand vous prenez le colis, tout vient avec.

Notre modèle `Task` est très minimaliste : un titre, une description,
un statut. Dans une vraie application de gestion de tâches, on veut
pouvoir assigner une priorité, ajouter des tags, fixer une date
d'échéance. MongoDB excelle dans ce domaine : contrairement aux bases
relationnelles où ajouter une liste de tags nécessiterait une table
de jointure, en NoSQL on peut simplement embarquer ces données
directement dans le document.

Quand embarquer plutôt que référencer ?

* Les données sont toujours lues avec le parent (on ne cherche jamais
  une priorité toute seule).
* Les données n'ont pas de sens en dehors du parent.
* Le sous-objet ne grandira pas de manière incontrôlée (une liste de
  3-5 tags, oui ; un historique de 10 000 commentaires, non).

#### Exemple pratique : enrichir le modèle Task {id="exemple-pratique-enrichir-task"}

Commençons par créer un enum pour les niveaux de priorité :

```java
package com.example.doitnow.model;

public enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    URGENT
}
```

Puis enrichissons notre entité `Task` avec les nouveaux champs :

```java
@Data
@Document(collection = "tasks")
public class Task {

    @Id
    private String id;

    @Indexed
    private String title;

    private String description;

    private boolean completed;

    @Indexed
    private String userId;

    // Valeur par défaut : MEDIUM
    @NotNull(message =
        "La priorité est obligatoire")
    private Priority priority = Priority.MEDIUM;

    // Liste libre de tags embarqués
    private List<String> tags = new ArrayList<>();

    // Date d'échéance (peut être null)
    @FutureOrPresent(message =
        "La date d'échéance ne peut pas "
        + "être dans le passé")
    private LocalDate dueDate;
}
```

Le document résultant dans MongoDB ressemblera à ceci :

```json
{
  "_id": "664a1b2c3d4e5f6a7b8c9d0e",
  "title": "Rédiger le rapport Q3",
  "description": "Inclure les chiffres de vente",
  "completed": false,
  "userId": "664a1b2c3d4e5f6a7b8c9d01",
  "priority": "HIGH",
  "tags": ["rapport", "finance", "Q3"],
  "dueDate": "2025-10-15"
}
```

Remarquez comment la liste `tags` est directement embarquée dans le
document, sans collection séparée. C'est la force du modèle
document : les données qui voyagent ensemble vivent ensemble.

#### Exemple pratique : nouvelles query methods {id="exemple-pratique-query-methods-enrichies"}

Nous pouvons maintenant ajouter des méthodes de recherche qui
exploitent ces nouveaux champs :

```java
public interface TaskRepository
        extends MongoRepository<Task, String> {

    List<Task> findByUserId(String userId);

    Optional<Task> findByIdAndUserId(
        String id, String userId
    );

    // Filtrer par priorité pour un utilisateur
    List<Task> findByUserIdAndPriority(
        String userId, Priority priority
    );

    // Chercher par tag (dans la liste embarquée)
    List<Task> findByUserIdAndTagsContaining(
        String userId, String tag
    );

    // Tâches en retard : échéance passée + non
    // complétées
    List<Task> findByUserIdAndDueDateBeforeAndCompletedFalse(
        String userId, LocalDate date
    );
}
```

La méthode `findByUserIdAndTagsContaining` illustre la puissance des
query methods de Spring Data : même pour chercher dans une liste
embarquée, il suffit d'utiliser le mot-clé `Containing`.

#### Exercice 2

Enrichissez le modèle `Task` et créez les endpoints correspondants.

**Consignes :**

1. Ajoutez les champs `priority` (enum), `tags` (liste de strings) et
   `dueDate` (LocalDate) à `Task`.
2. Mettez à jour la validation (`@NotNull` sur priority,
   `@FutureOrPresent` sur dueDate).
3. Ajoutez les query methods correspondantes dans `TaskRepository`.
4. Créez les endpoints suivants dans `TaskController` :
   `GET /api/tasks/overdue` (tâches en retard de l'utilisateur
   connecté), `GET /api/tasks?priority=HIGH` (filtre par priorité),
   `GET /api/tasks?tag=finance` (filtre par tag).
5. Testez avec Postman en créant des tâches avec différentes
   priorités, tags et échéances.

##### Correction exercice 2 {collapsible="true"}

**Modèle `Priority.java` :**

```java
package com.example.doitnow.model;

public enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    URGENT
}
```

**Modèle `Task.java` enrichi :**

Reportez-vous au code complet de l'exemple pratique ci-dessus.

**Méthodes ajoutées dans `TaskService.java` :**

```java
public List<Task> getTasksByPriority(
        Priority priority) {
    return taskRepository.findByUserIdAndPriority(
        getCurrentUserId(), priority);
}

public List<Task> getTasksByTag(String tag) {
    return taskRepository
        .findByUserIdAndTagsContaining(
            getCurrentUserId(), tag);
}

public List<Task> getOverdueTasks() {
    return taskRepository
        .findByUserIdAndDueDateBeforeAndCompletedFalse(
            getCurrentUserId(), LocalDate.now());
}
```

**Endpoints dans `TaskController.java` :**

```java
@GetMapping
public ResponseEntity<List<Task>> getTasks(
        @RequestParam(required = false)
            Priority priority,
        @RequestParam(required = false)
            String tag) {
    if (priority != null) {
        return ResponseEntity.ok(
            taskService.getTasksByPriority(priority));
    }
    if (tag != null) {
        return ResponseEntity.ok(
            taskService.getTasksByTag(tag));
    }
    return ResponseEntity.ok(
        taskService.getAllTasks());
}

@GetMapping("/overdue")
public ResponseEntity<List<Task>> getOverdueTasks() {
    return ResponseEntity.ok(
        taskService.getOverdueTasks());
}
```

## Exercice final

Vous travaillez pour une startup qui développe un outil de gestion de
projets. Le product owner vous demande de mettre en place l'isolation
des données entre les membres de l'équipe et d'enrichir les tickets
avec des métadonnées.

**Consignes :**

1. Partez de votre application DoItNow existante (module 6).
2. Ajoutez le champ `userId` dans `Task` et modifiez le service pour
   isoler les données.
3. Ajoutez les champs `priority`, `tags` et `dueDate` avec la
   validation appropriée.
4. Créez un endpoint `GET /api/tasks/overdue` qui retourne les tâches
   en retard de l'utilisateur connecté.
5. Créez un scénario de test complet avec deux utilisateurs qui créent
   chacun des tâches variées (différentes priorités, tags, échéances)
   et vérifiez que l'isolation fonctionne parfaitement.

### Correction exercice final {collapsible="true"}

La correction complète combine les éléments des exercices 1 et 2.
Voici le récapitulatif des fichiers modifiés :

**`model/Priority.java`** (nouveau fichier) :

```java
package com.example.doitnow.model;

public enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    URGENT
}
```

**`model/Task.java`** (version complète) :

```java
package com.example.doitnow.model;

import jakarta.validation.constraints.FutureOrPresent;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import lombok.Data;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.mapping.Document;

import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

@Data
@Document(collection = "tasks")
public class Task {

    @Id
    private String id;

    @Indexed
    @NotBlank(message = "Le titre est obligatoire")
    private String title;

    private String description;

    private boolean completed;

    @Indexed
    private String userId;

    @NotNull(message =
        "La priorité est obligatoire")
    private Priority priority = Priority.MEDIUM;

    private List<String> tags = new ArrayList<>();

    @FutureOrPresent(message =
        "La date d'échéance ne peut pas "
        + "être dans le passé")
    private LocalDate dueDate;
}
```

**`repository/TaskRepository.java`** (version complète) :

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Priority;
import com.example.doitnow.model.Task;
import org.springframework.data.mongodb.repository
    .MongoRepository;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

public interface TaskRepository
        extends MongoRepository<Task, String> {

    List<Task> findByUserId(String userId);

    Optional<Task> findByIdAndUserId(
        String id, String userId
    );

    List<Task> findByUserIdAndPriority(
        String userId, Priority priority
    );

    List<Task> findByUserIdAndTagsContaining(
        String userId, String tag
    );

    List<Task> findByUserIdAndDueDateBeforeAndCompletedFalse(
        String userId, LocalDate date
    );
}
```

**`service/TaskService.java`** (version complète) :

```java
package com.example.doitnow.service;

import com.example.doitnow.exception
    .ResourceNotFoundException;
import com.example.doitnow.model.Priority;
import com.example.doitnow.model.Task;
import com.example.doitnow.model.User;
import com.example.doitnow.repository.TaskRepository;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context
    .SecurityContextHolder;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.List;

@Service
public class TaskService {

    private final TaskRepository taskRepository;

    public TaskService(
            TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }

    private String getCurrentUserId() {
        Authentication auth = SecurityContextHolder
                .getContext().getAuthentication();
        User user = (User) auth.getPrincipal();
        return user.getId();
    }

    public List<Task> getAllTasks() {
        return taskRepository
                .findByUserId(getCurrentUserId());
    }

    public Task getTaskById(String id) {
        return taskRepository
            .findByIdAndUserId(id, getCurrentUserId())
            .orElseThrow(() ->
                new ResourceNotFoundException(
                    "Tâche introuvable : " + id));
    }

    public Task createTask(Task task) {
        task.setUserId(getCurrentUserId());
        return taskRepository.save(task);
    }

    public Task updateTask(
            String id, Task updatedTask) {
        Task existing = getTaskById(id);
        existing.setTitle(updatedTask.getTitle());
        existing.setDescription(
            updatedTask.getDescription());
        existing.setCompleted(
            updatedTask.isCompleted());
        existing.setPriority(
            updatedTask.getPriority());
        existing.setTags(updatedTask.getTags());
        existing.setDueDate(
            updatedTask.getDueDate());
        return taskRepository.save(existing);
    }

    public void deleteTask(String id) {
        Task existing = getTaskById(id);
        taskRepository.delete(existing);
    }

    public List<Task> getTasksByPriority(
            Priority priority) {
        return taskRepository
            .findByUserIdAndPriority(
                getCurrentUserId(), priority);
    }

    public List<Task> getTasksByTag(String tag) {
        return taskRepository
            .findByUserIdAndTagsContaining(
                getCurrentUserId(), tag);
    }

    public List<Task> getOverdueTasks() {
        return taskRepository
            .findByUserIdAndDueDateBeforeAndCompletedFalse(
                getCurrentUserId(), LocalDate.now());
    }
}
```

**`controller/TaskController.java`** (version complète) :

```java
package com.example.doitnow.controller;

import com.example.doitnow.model.Priority;
import com.example.doitnow.model.Task;
import com.example.doitnow.service.TaskService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/tasks")
public class TaskController {

    private final TaskService taskService;

    public TaskController(TaskService taskService) {
        this.taskService = taskService;
    }

    @GetMapping
    public ResponseEntity<List<Task>> getTasks(
            @RequestParam(required = false)
                Priority priority,
            @RequestParam(required = false)
                String tag) {
        if (priority != null) {
            return ResponseEntity.ok(
                taskService.getTasksByPriority(
                    priority));
        }
        if (tag != null) {
            return ResponseEntity.ok(
                taskService.getTasksByTag(tag));
        }
        return ResponseEntity.ok(
            taskService.getAllTasks());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Task> getTaskById(
            @PathVariable String id) {
        return ResponseEntity.ok(
            taskService.getTaskById(id));
    }

    @PostMapping
    public ResponseEntity<Task> createTask(
            @Valid @RequestBody Task task) {
        Task created = taskService.createTask(task);
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(created);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Task> updateTask(
            @PathVariable String id,
            @Valid @RequestBody Task task) {
        return ResponseEntity.ok(
            taskService.updateTask(id, task));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteTask(
            @PathVariable String id) {
        taskService.deleteTask(id);
        return ResponseEntity.noContent().build();
    }

    @GetMapping("/overdue")
    public ResponseEntity<List<Task>>
            getOverdueTasks() {
        return ResponseEntity.ok(
            taskService.getOverdueTasks());
    }
}
```

## Conclusion de la partie

Dans cette partie, vous avez appris à isoler les données entre
utilisateurs en ajoutant un champ `userId` référençant le propriétaire
de chaque tâche, et en filtrant systématiquement toutes les opérations
dans la couche Service. Vous avez aussi enrichi le modèle `Task` avec
des données embarquées : un enum `Priority`, une liste de tags et une
date d'échéance. Ces enrichissements exploitent la flexibilité du
modèle document de MongoDB, sans nécessiter de tables de jointure
comme en SQL. Votre application commence à ressembler à un vrai outil
de production.
