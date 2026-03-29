# TP : Application DoItNow « Production-Ready »

## Introduction

### Contexte du TP

Vous êtes développeur back-end dans une startup qui vient de décrocher
un premier client important. Le client souhaite un outil de gestion de
tâches pour ses équipes. Le prototype que vous avez développé lors des
modules précédents a convaincu le client, mais il exige maintenant des
fonctionnalités de production avant de signer le contrat : isolation
des données entre utilisateurs, recherche avancée, pagination des
résultats, et un tableau de bord statistique. Vous disposez d'une
journée pour livrer cette version.

### Objectifs du TP

1. Isoler les tâches par utilisateur grâce au champ `userId`.
2. Enrichir le modèle de données avec priorité, tags et date
   d'échéance.
3. Implémenter l'auditing automatique, la recherche full-text et la
   pagination.
4. Construire un tableau de bord statistique avec `MongoTemplate`.
5. Pré-remplir la base avec des données de démonstration et gérer les
   erreurs de doublon.

### Durée estimée

3 à 4 heures.

### Prérequis techniques

* Application DoItNow fonctionnelle (module 6) avec MongoDB, Spring
  Security et JWT.
* Docker Desktop avec le conteneur MongoDB en fonctionnement.
* Postman ou un client HTTP équivalent.
* MongoDB Compass pour inspecter les données.

## Étape 1 : Isolation des données par utilisateur

### 1.1 Modifier le modèle Task

Ajoutez le champ `userId` (de type `String`, indexé) dans votre
entité `Task`. Ce champ stockera l'identifiant de l'utilisateur
propriétaire de la tâche.

### 1.2 Mettre à jour le repository

Ajoutez les query methods suivantes dans `TaskRepository` :

* `List<Task> findByUserId(String userId)` : récupérer toutes les
  tâches d'un utilisateur.
* `Optional<Task> findByIdAndUserId(String id, String userId)` :
  récupérer une tâche en vérifiant son appartenance.

### 1.3 Modifier le service

Modifiez `TaskService` pour :

* Extraire le `userId` depuis le `SecurityContextHolder` via une
  méthode utilitaire `getCurrentUserId()`.
* Filtrer toutes les opérations (lecture, création, mise à jour,
  suppression) par le `userId` de l'utilisateur connecté.
* Injecter automatiquement le `userId` lors de la création d'une
  tâche.

### 1.4 Vérifier l'isolation

Créez deux utilisateurs (par exemple `alice@test.com` et
`bob@test.com`), créez des tâches avec chaque utilisateur, puis
vérifiez qu'Alice ne voit pas les tâches de Bob et inversement.

## Étape 2 : Enrichissement du modèle de données

### 2.1 Créer l'enum Priority

Créez l'enum `Priority` dans le package `model` avec les valeurs
`LOW`, `MEDIUM`, `HIGH` et `URGENT`.

### 2.2 Enrichir l'entité Task

Ajoutez les champs suivants à `Task` :

* `priority` (type `Priority`) avec une valeur par défaut `MEDIUM` et
  la validation `@NotNull`.
* `tags` (type `List<String>`) initialisée comme liste vide.
* `dueDate` (type `LocalDate`) avec la validation `@FutureOrPresent`.

### 2.3 Ajouter les query methods

Ajoutez dans `TaskRepository` les méthodes pour filtrer par priorité,
par tag et pour récupérer les tâches en retard.

### 2.4 Créer les endpoints

Ajoutez dans `TaskController` :

* Le filtrage par priorité via `GET /api/tasks?priority=HIGH`.
* Le filtrage par tag via `GET /api/tasks?tag=finance`.
* L'endpoint `GET /api/tasks/overdue` pour les tâches en retard.

## Étape 3 : Auditing et recherche avancée

### 3.1 Activer l'auditing

Ajoutez `@EnableMongoAuditing` sur votre classe principale et les
champs `@CreatedDate` / `@LastModifiedDate` dans `Task`. Ajoutez
aussi `@CreatedDate` dans `User`.

### 3.2 Implémenter la recherche full-text

Ajoutez dans `TaskRepository` une méthode `searchTasks` annotée
`@Query` qui recherche un mot-clé dans le titre **ou** la description
de l'utilisateur connecté (insensible à la casse).

### 3.3 Créer l'endpoint de recherche

Créez l'endpoint `GET /api/tasks/search?q=rapport` dans
`TaskController`.

### 3.4 Vérifier

* Créez une tâche, vérifiez dans MongoDB Compass que `createdAt` et
  `updatedAt` sont remplis.
* Modifiez la tâche, vérifiez que `updatedAt` a changé mais pas
  `createdAt`.
* Testez la recherche avec différents mots-clés.

## Étape 4 : Pagination, statistiques et initialisation

### 4.1 Paginer les résultats

Ajoutez des versions paginées de `findByUserId` et `searchTasks` dans
le repository. Modifiez le service et le controller pour accepter les
paramètres `page`, `size`, `sortBy` et `direction`.

### 4.2 Construire le tableau de bord

Créez le DTO `TaskStats` et le service `TaskStatsService` qui utilise
`MongoTemplate` pour calculer : total, complétées, en attente, en
retard, taux de complétion, et répartition par priorité. Exposez ces
données via `GET /api/tasks/stats`.

### 4.3 Initialiser les données de démonstration

Créez un `DataInitializer` qui insère un utilisateur admin et au
moins 8 tâches variées au premier démarrage (seeding conditionnel).

### 4.4 Gérer les doublons

Ajoutez un handler `DuplicateKeyException` dans votre
`GlobalExceptionHandler` pour retourner une réponse 409 Conflict
propre.

### 4.5 Validation finale

Effectuez le scénario de test suivant :

1. Supprimez la base de données (ou les collections) pour repartir
   de zéro.
2. Démarrez l'application : vérifiez que les données de démonstration
   sont créées.
3. Redémarrez : vérifiez que les données ne sont pas dupliquées.
4. Connectez-vous avec l'utilisateur admin.
5. `GET /api/tasks?page=0&size=3` : vérifiez la pagination.
6. `GET /api/tasks/search?q=rapport` : vérifiez la recherche.
7. `GET /api/tasks/overdue` : vérifiez les tâches en retard.
8. `GET /api/tasks/stats` : vérifiez les statistiques.
9. `POST /api/auth/register` avec `admin@doitnow.com` : vérifiez
   le 409.

## Correction du TP {collapsible="true"}

La correction de ce TP correspond à l'ensemble des modifications
décrites dans chaque partie du module 8. Voici le récapitulatif
complet de tous les fichiers.

---

**`DoItNowApplication.java`**

```java
package com.example.doitnow;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure
    .SpringBootApplication;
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

---

**`model/Priority.java`** (nouveau)

```java
package com.example.doitnow.model;

public enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    URGENT
}
```

---

**`model/Task.java`** (version complète)

```java
package com.example.doitnow.model;

import jakarta.validation.constraints.FutureOrPresent;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import lombok.Data;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.Id;
import org.springframework.data.annotation
    .LastModifiedDate;
import org.springframework.data.mongodb.core.index
    .Indexed;
import org.springframework.data.mongodb.core.mapping
    .Document;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Data
@Document(collection = "tasks")
public class Task {

    @Id
    private String id;

    @Indexed
    @NotBlank(message =
        "Le titre est obligatoire")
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

    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

---

**`model/User.java`** (version complète)

```java
package com.example.doitnow.model;

import lombok.Data;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index
    .Indexed;
import org.springframework.data.mongodb.core.mapping
    .Document;
import org.springframework.security.core
    .GrantedAuthority;
import org.springframework.security.core.authority
    .SimpleGrantedAuthority;
import org.springframework.security.core.userdetails
    .UserDetails;

import java.time.LocalDateTime;
import java.util.Collection;
import java.util.List;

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

    @Override
    public Collection<? extends GrantedAuthority>
            getAuthorities() {
        return List.of(
            new SimpleGrantedAuthority("ROLE_USER"));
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

---

**`repository/TaskRepository.java`** (version complète)

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Priority;
import com.example.doitnow.model.Task;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.mongodb.repository
    .MongoRepository;
import org.springframework.data.mongodb.repository
    .Query;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

public interface TaskRepository
        extends MongoRepository<Task, String> {

    // Versions non paginées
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

    // Versions paginées
    Page<Task> findByUserId(
        String userId, Pageable pageable
    );

    // Requêtes @Query
    @Query("{ 'userId': ?0, 'completed': false, "
         + "'dueDate': { $lte: ?1 } }")
    List<Task> findOverdueTasks(
        String userId, LocalDate now
    );

    @Query("{ 'userId': ?0, $or: [ "
         + "{ 'title': "
         + "{ $regex: ?1, $options: 'i' } }, "
         + "{ 'description': "
         + "{ $regex: ?1, $options: 'i' } } "
         + "] }")
    List<Task> searchTasks(
        String userId, String keyword
    );

    @Query("{ 'userId': ?0, $or: [ "
         + "{ 'title': "
         + "{ $regex: ?1, $options: 'i' } }, "
         + "{ 'description': "
         + "{ $regex: ?1, $options: 'i' } } "
         + "] }")
    Page<Task> searchTasks(
        String userId, String keyword,
        Pageable pageable
    );
}
```

---

**`repository/UserRepository.java`** (inchangé)

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.User;
import org.springframework.data.mongodb.repository
    .MongoRepository;

import java.util.Optional;

public interface UserRepository
        extends MongoRepository<User, String> {

    Optional<User> findByEmail(String email);
}
```

---

**`dto/TaskStats.java`** (nouveau)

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

---

**`service/TaskService.java`** (version complète)

```java
package com.example.doitnow.service;

import com.example.doitnow.exception
    .ResourceNotFoundException;
import com.example.doitnow.model.Priority;
import com.example.doitnow.model.Task;
import com.example.doitnow.model.User;
import com.example.doitnow.repository.TaskRepository;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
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

    // Version paginée
    public Page<Task> getAllTasks(
            int page, int size,
            String sortBy, String direction) {
        Sort sort =
            direction.equalsIgnoreCase("desc")
                ? Sort.by(sortBy).descending()
                : Sort.by(sortBy).ascending();
        Pageable pageable =
            PageRequest.of(page, size, sort);
        return taskRepository.findByUserId(
            getCurrentUserId(), pageable);
    }

    public Task getTaskById(String id) {
        return taskRepository
            .findByIdAndUserId(
                id, getCurrentUserId())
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
            .findOverdueTasks(
                getCurrentUserId(),
                LocalDate.now());
    }

    public Page<Task> searchTasks(
            String keyword,
            int page, int size) {
        Pageable pageable = PageRequest.of(
            page, size,
            Sort.by("createdAt").descending());
        return taskRepository.searchTasks(
            getCurrentUserId(),
            keyword, pageable);
    }
}
```

---

**`service/TaskStatsService.java`** (nouveau)

```java
package com.example.doitnow.service;

import com.example.doitnow.dto.TaskStats;
import com.example.doitnow.model.Task;
import org.springframework.data.mongodb.core
    .MongoTemplate;
import org.springframework.data.mongodb.core
    .aggregation.Aggregation;
import org.springframework.data.mongodb.core
    .aggregation.AggregationResults;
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

    public TaskStats getStatsForUser(
            String userId) {
        TaskStats stats = new TaskStats();

        // Total
        Query baseQuery = new Query(
            Criteria.where("userId").is(userId));
        long total = mongoTemplate
            .count(baseQuery, Task.class);
        stats.setTotal(total);

        // Complétées
        Query completedQuery = new Query(
            Criteria.where("userId").is(userId)
                .and("completed").is(true));
        long completed = mongoTemplate
            .count(completedQuery, Task.class);
        stats.setCompleted(completed);
        stats.setPending(total - completed);

        // En retard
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

        // Agrégation par priorité
        Aggregation aggByPriority =
            Aggregation.newAggregation(
                Aggregation.match(
                    Criteria.where("userId")
                        .is(userId)),
                Aggregation.group("priority")
                    .count().as("count"),
                Aggregation.project("count")
                    .and("_id").as("priority"));

        AggregationResults<org.bson.Document>
            results = mongoTemplate.aggregate(
                aggByPriority, "tasks",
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

---

**`controller/TaskController.java`** (version complète)

```java
package com.example.doitnow.controller;

import com.example.doitnow.dto.TaskStats;
import com.example.doitnow.model.Priority;
import com.example.doitnow.model.Task;
import com.example.doitnow.model.User;
import com.example.doitnow.service.TaskService;
import com.example.doitnow.service.TaskStatsService;
import jakarta.validation.Valid;
import org.springframework.data.domain.Page;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context
    .SecurityContextHolder;
import org.springframework.web.bind.annotation.*;

import java.util.List;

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

    @GetMapping
    public Page<Task> getTasks(
            @RequestParam(defaultValue = "0")
                int page,
            @RequestParam(defaultValue = "10")
                int size,
            @RequestParam(
                defaultValue = "createdAt")
                String sortBy,
            @RequestParam(defaultValue = "desc")
                String direction) {
        return taskService.getAllTasks(
            page, size, sortBy, direction);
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
        Task created =
            taskService.createTask(task);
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

    @GetMapping("/stats")
    public TaskStats getStats() {
        Authentication auth =
            SecurityContextHolder.getContext()
                .getAuthentication();
        User user = (User) auth.getPrincipal();
        return taskStatsService
            .getStatsForUser(user.getId());
    }
}
```

---

**`controller/AuthController.java`** (inchangé)

```java
package com.example.doitnow.controller;

import com.example.doitnow.model.User;
import com.example.doitnow.security.JwtUtil;
import com.example.doitnow.service.UserService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.authentication
    .AuthenticationManager;
import org.springframework.security.authentication
    .UsernamePasswordAuthenticationToken;
import org.springframework.security.core
    .Authentication;
import org.springframework.security.core.userdetails
    .UserDetails;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final UserService userService;
    private final AuthenticationManager
        authenticationManager;
    private final JwtUtil jwtUtil;

    public AuthController(
            UserService userService,
            AuthenticationManager
                authenticationManager,
            JwtUtil jwtUtil) {
        this.userService = userService;
        this.authenticationManager =
            authenticationManager;
        this.jwtUtil = jwtUtil;
    }

    @PostMapping("/register")
    public ResponseEntity<Map<String, String>>
            register(@RequestBody User user) {
        userService.register(user);
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(Map.of("message",
                "Utilisateur enregistré "
                + "avec succès"));
    }

    @PostMapping("/login")
    public ResponseEntity<Map<String, String>>
            login(@RequestBody User user) {
        Authentication authentication =
            authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                    user.getEmail(),
                    user.getPassword()));
        UserDetails userDetails =
            (UserDetails) authentication
                .getPrincipal();
        String token = jwtUtil.generateToken(
            userDetails.getUsername());
        return ResponseEntity.ok(
            Map.of("token", token));
    }
}
```

---

**`exception/GlobalExceptionHandler.java`** (version complète)

```java
package com.example.doitnow.exception;

import org.springframework.dao
    .DuplicateKeyException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind
    .MethodArgumentNotValidException;
import org.springframework.web.bind.annotation
    .ExceptionHandler;
import org.springframework.web.bind.annotation
    .RestControllerAdvice;

import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class)
    public ResponseEntity<Map<String, String>>
            handleNotFound(
                ResourceNotFoundException ex) {
        Map<String, String> error = new HashMap<>();
        error.put("error", "Non trouvé");
        error.put("message", ex.getMessage());
        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(error);
    }

    @ExceptionHandler(
        MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>>
            handleValidation(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult()
            .getFieldErrors()
            .forEach(err -> errors.put(
                err.getField(),
                err.getDefaultMessage()));
        return ResponseEntity.badRequest()
            .body(errors);
    }

    @ExceptionHandler(DuplicateKeyException.class)
    public ResponseEntity<Map<String, String>>
            handleDuplicateKey(
                DuplicateKeyException ex) {
        Map<String, String> error = new HashMap<>();
        error.put("error", "Conflit");
        error.put("message",
            "Un enregistrement avec cette "
            + "valeur unique existe déjà. "
            + "Vérifiez que l'email n'est "
            + "pas déjà utilisé.");
        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(error);
    }
}
```

---

**`config/DataInitializer.java`** (nouveau)

```java
package com.example.doitnow.config;

import com.example.doitnow.model.Priority;
import com.example.doitnow.model.Task;
import com.example.doitnow.model.User;
import com.example.doitnow.repository
    .TaskRepository;
import com.example.doitnow.repository
    .UserRepository;
import org.springframework.boot.CommandLineRunner;
import org.springframework.security.crypto.password
    .PasswordEncoder;
import org.springframework.stereotype.Component;

import java.time.LocalDate;
import java.util.List;

@Component
public class DataInitializer
        implements CommandLineRunner {

    private final UserRepository userRepository;
    private final TaskRepository taskRepository;
    private final PasswordEncoder passwordEncoder;

    public DataInitializer(
            UserRepository userRepository,
            TaskRepository taskRepository,
            PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.taskRepository = taskRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @Override
    public void run(String... args) {
        if (userRepository.count() > 0) {
            System.out.println(
                "Base déjà initialisée. "
                + "Seeding ignoré.");
            return;
        }

        System.out.println(
            "Initialisation des données "
            + "de démonstration...");

        User admin = new User();
        admin.setEmail("admin@doitnow.com");
        admin.setPassword(
            passwordEncoder.encode("admin123"));
        admin = userRepository.save(admin);

        List<Task> tasks = List.of(
            createTask(
                "Rédiger le rapport Q3",
                "Inclure les chiffres de vente",
                Priority.HIGH,
                List.of("rapport", "finance"),
                LocalDate.now().plusDays(7),
                false, admin.getId()),
            createTask(
                "Préparer la réunion client",
                "Slides + démo",
                Priority.URGENT,
                List.of("client", "présentation"),
                LocalDate.now().plusDays(2),
                false, admin.getId()),
            createTask(
                "Mettre à jour la documentation",
                "API endpoints",
                Priority.MEDIUM,
                List.of("docs", "technique"),
                LocalDate.now().plusDays(14),
                false, admin.getId()),
            createTask(
                "Corriger le bug #42",
                "NullPointerException en prod",
                Priority.HIGH,
                List.of("bug", "production"),
                LocalDate.now().minusDays(1),
                false, admin.getId()),
            createTask(
                "Organiser le team building",
                "Réserver le restaurant",
                Priority.LOW,
                List.of("équipe", "social"),
                LocalDate.now().plusDays(30),
                false, admin.getId()),
            createTask(
                "Déployer la v2.1",
                "Suivre la checklist",
                Priority.HIGH,
                List.of("déploiement"),
                LocalDate.now().minusDays(3),
                true, admin.getId()),
            createTask(
                "Revoir les pull requests",
                "3 PR en attente",
                Priority.MEDIUM,
                List.of("code-review"),
                LocalDate.now().plusDays(1),
                true, admin.getId()),
            createTask(
                "Commander les fournitures",
                "Post-it, marqueurs",
                Priority.LOW,
                List.of("admin", "bureau"),
                LocalDate.now().plusDays(10),
                false, admin.getId()));

        taskRepository.saveAll(tasks);
        System.out.println(tasks.size()
            + " tâches créées pour "
            + admin.getEmail());
    }

    private Task createTask(
            String title, String description,
            Priority priority,
            List<String> tags,
            LocalDate dueDate,
            boolean completed,
            String userId) {
        Task task = new Task();
        task.setTitle(title);
        task.setDescription(description);
        task.setPriority(priority);
        task.setTags(tags);
        task.setDueDate(dueDate);
        task.setCompleted(completed);
        task.setUserId(userId);
        return task;
    }
}
```

---

**Récapitulatif des fichiers :**

| Fichier | Action |
|---|---|
| `DoItNowApplication.java` | Modifié : ajout `@EnableMongoAuditing` |
| `model/Priority.java` | Nouveau |
| `model/Task.java` | Modifié : userId, priority, tags, dueDate, auditing |
| `model/User.java` | Modifié : ajout `@CreatedDate` |
| `repository/TaskRepository.java` | Modifié : query methods, `@Query`, pagination |
| `repository/UserRepository.java` | Inchangé |
| `dto/TaskStats.java` | Nouveau |
| `service/TaskService.java` | Modifié : filtrage userId, pagination, recherche |
| `service/TaskStatsService.java` | Nouveau |
| `service/UserService.java` | Inchangé |
| `controller/TaskController.java` | Modifié : endpoints enrichis |
| `controller/AuthController.java` | Inchangé |
| `exception/GlobalExceptionHandler.java` | Modifié : handler DuplicateKeyException |
| `config/DataInitializer.java` | Nouveau |
