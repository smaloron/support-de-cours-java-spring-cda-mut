# Module 3 : Gérer les endpoints REST et la logique métier

Nous avons posé les fondations de notre maison au module 2. L'application démarre, elle a une adresse (un port), mais si
on frappe à la porte, personne ne répond, à part un simple message de bienvenue. Il est temps de construire les pièces,
les couloirs et de définir ce qui se passe dans chacune d'elles.

Ce module est le cœur de la construction de notre API. Nous allons traduire le plan d'architecte du module 1 en code
fonctionnel. Nous allons créer les "pièces" (nos couches `Controller`, `Service`, `Repository`), les relier entre elles
et leur donner à chacune un rôle précis.

Imaginez que nous construisons le système de commande de notre restaurant. Le `Controller` est le serveur qui prend la
commande, le `Service` est le chef qui applique la recette, et le `Repository` est le commis qui va chercher les
ingrédients dans le garde-manger. À la fin de ce module, notre "cuisine" sera entièrement opérationnelle, même si pour
l'instant, notre "garde-manger" est un simple carnet de notes (une persistance en mémoire).

## Objectifs Pédagogiques

À l'issue de ce module, vous serez capable de :

* **Implémenter** une API REST complète avec les opérations CRUD (Create, Read, Update, Delete).
* **Appliquer** concrètement l'architecture en 3 couches (Controller, Service, Repository).
* **Maîtriser** le concept d'Injection de Dépendances pour lier les couches de manière souple.
* **Utiliser** une simulation de persistance en mémoire pour vous concentrer sur la logique de l'API.
* **Créer et utiliser** des DTOs (Data Transfer Objects) pour découpler votre API de votre modèle de données interne.

## Notions Abordées et Compétences REAC

Ce module est très dense et pratique. Il met en application les concepts théoriques du module 1.

* **Mapping des requêtes HTTP :** `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`.
* **Extraction de données :** `@PathVariable`, `@RequestBody`.
* **Data Transfer Objects (DTO) :** Isoler le modèle de données de l'API.
* **Composants Spring :** `@RestController`, `@Service`, `@Repository`.
* **Injection de Dépendances (DI) :** Le principe fondamental de Spring.
* **Interfaces et Implémentations :** Programmer vers une abstraction pour la couche de persistance.

Ces notions sont au centre des compétences du REAC :

* **CCP 1 - Concevoir et développer les composants d'interface utilisateur :** L'API REST est le contrat sur lequel s'
  appuiera l'interface utilisateur. Définir des DTOs propres est une partie essentielle de ce contrat.
* **CCP 2 - Concevoir et développer la persistance des données :** En créant une interface `Repository`, nous
  définissons le contrat de la persistance, même si l'implémentation est encore en mémoire.
* **CCP 3 - Concevoir et développer une application multicouche répartie :** Ce module est une mise en pratique complète
  de la conception et du développement d'une application multicouche.

---

## 1. La Couche Controller : Le Point de Contact

Le `Controller` est la façade de notre API. C'est le seul point d'entrée pour les requêtes venant de l'extérieur. Son
rôle n'est PAS de faire des calculs ou de parler à la base de données. Son rôle est de gérer le protocole HTTP.

**Analogie :** C'est le réceptionniste d'un hôtel. Il accueille le client (la requête HTTP), comprend sa demande ("je
veux la chambre 201", "je veux réserver une chambre"), et transmet la demande au service compétent (le `Service`). Il ne
fait pas le ménage dans la chambre lui-même.

Pour notre `TaskController`, nous allons définir des méthodes pour chaque action CRUD.

```java
package com.example.doitnow.controller;

// ... imports

@RestController
@RequestMapping("/api/tasks") // Préfixe commun pour tous les endpoints de ce contrôleur
public class TaskController {

    // ... la liaison avec le service viendra plus tard

    // GET /api/tasks/{id}
    @GetMapping("/{id}")
    public TaskDTO getTaskById(@PathVariable String id) {
        // Logique pour récupérer une tâche...
        return null; // Temporaire
    }

    // POST /api/tasks
    @PostMapping
    public TaskDTO createTask(/* ... */) {
        // Logique pour créer une tâche...
        return null; // Temporaire
    }

    // ... autres méthodes PUT et DELETE
}
```

**Nouvelles annotations :**

* `@RequestMapping("/api/tasks")` : Applique un préfixe d'URL à toutes les méthodes de cette classe. C'est plus propre
  que de le répéter partout.
* `@PathVariable` : Extrait une partie de l'URL (ici, `{id}`) pour l'utiliser comme paramètre de méthode. Par exemple,
  pour `/api/tasks/123`, `id` vaudra `"123"`.

---

## 2. DTOs : L'Art de Ne Pas Tout Révéler

Un problème se pose rapidement : notre modèle de données interne (`Task`) peut contenir des informations que nous ne
voulons pas exposer, ou bien sa structure n'est pas idéale pour une API.

**Analogie :** Le menu d'un restaurant (l'API) est une version simplifiée de la fiche de recette technique utilisée en
cuisine (le modèle de données). Le menu ne mentionne pas la quantité exacte de sel ou la marque de l'huile d'olive. Il
présente juste ce que le client a besoin de savoir.

Les **Data Transfer Objects (DTOs)** servent à ça. Ce sont de simples classes qui définissent la structure des données
envoyées et reçues par notre API.

Nous aurons besoin de deux DTOs pour les tâches :

1. `CreateTaskDTO` : Pour les données nécessaires à la création d'une tâche (le client ne fournit pas d'ID ou de date de
   création).
2. `TaskDTO` : Pour représenter une tâche complète dans les réponses de l'API.

```java
// DTO pour la création d'une tâche
// Pas d'ID, pas de date de création, pas de statut 'completed'
public class CreateTaskDTO {
    private String title;
    private String description;
    // Getters et Setters...
}

// DTO pour l'affichage d'une tâche
// Contient toutes les infos utiles pour le client
public class TaskDTO {
    private String id;
    private String title;
    private String description;
    private boolean completed;
    // Getters et Setters...
}
```

Maintenant, nous pouvons utiliser ces DTOs dans notre `Controller`. L'annotation `@RequestBody` indique à Spring de
prendre le corps JSON de la requête et de le transformer en un objet Java.

```java
// Dans TaskController.java
@PostMapping
public TaskDTO createTask(@RequestBody CreateTaskDTO taskToCreate) {
    // ...
    return null;
}
```

<br/>

> **Bonne pratique :** Utiliser des DTOs est l'une des meilleures pratiques pour la conception d'API. Elle découple
> votre "contrat" public (l'API) de vos détails d'implémentation internes (le modèle de données). Vous pouvez changer
> votre modèle de données sans casser tous les clients qui utilisent votre API.

---

## 3. L'Injection de Dépendances : L'Art de Ne Pas Créer d'Objets

Comment notre `TaskController` va-t-il parler au `TaskService` ? La mauvaise façon serait de faire
`TaskService service = new TaskService();` dans le contrôleur.

**Pourquoi est-ce mauvais ?**

* **Couplage fort :** Le `Controller` est maintenant responsable de la création du `Service`. Si le constructeur du
  `Service` change, il faut modifier le `Controller`.
* **Intestable :** Il est impossible de tester le `Controller` avec une fausse version (un "mock") du `Service`, car il
  crée lui-même la vraie version.

Spring propose une solution bien plus élégante : **l'Inversion de Contrôle (IoC)**, mise en œuvre par **l'Injection de
Dépendances (DI)**.

**Analogie :** Vous ne construisez pas votre propre voiture pour aller au travail. Vous demandez à une usine (le "
contexte" Spring) de vous en fournir une. Vous exprimez simplement votre besoin : "J'ai besoin d'une `Voiture`". Spring
vous la "livre" (l'injecte).

La meilleure façon de faire de l'injection de dépendances est via le **constructeur**.

```java

@RestController
@RequestMapping("/api/tasks")
public class TaskController {

    private final TaskService taskService;

    // Le TaskService est "injecté" par Spring lors de la création du TaskController
    public TaskController(TaskService taskService) {
        this.taskService = taskService;
    }

    // ... méthodes qui utilisent this.taskService ...
    @GetMapping("/{id}")
    public TaskDTO getTaskById(@PathVariable String id) {
        return taskService.findTaskById(id);
    }
}
```

Pour que cela fonctionne, il faut que Spring sache que `TaskService` existe et qu'il peut être injecté. On le déclare
comme un "composant" avec l'annotation `@Service`.

```java

@Service // Dit à Spring : "Ceci est un bean de service, gère-le !"
public class TaskService {
    // ...
}
```

Voici le diagramme de cette relation :

```plantuml
@startuml
!theme plain
skinparam class {
    backgroundColor #EEE
    ArrowColor #333
    BorderColor #333
}

class TaskController {
  - taskService: TaskService
  + TaskController(TaskService taskService)
}

class TaskService {
  // ...
}

TaskController o--> TaskService : "utilise (injecté)"
note top of TaskController : @RestController
note top of TaskService : @Service
@enduml
```

### Exercice 1 : Mettre en place l'injection

Le `TaskService` aura besoin du `TaskRepository`. Écrivez le code du constructeur de la classe `TaskService` pour
injecter correctement une dépendance de type `TaskRepository`. N'oubliez pas l'annotation de classe pour `TaskService`.

#### Correction exercice 1 {collapsible='true'}

```java
package com.example.doitnow.service;

import com.example.doitnow.repository.TaskRepository;
import org.springframework.stereotype.Service;

@Service
public class TaskService {

    private final TaskRepository taskRepository;

    // Injection de dépendances par le constructeur
    public TaskService(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }

    // ... autres méthodes
}
```

---

## 4. La Persistance Simulée : Une Interface et une `Map`

Nous ne voulons pas encore nous soucier de la base de données. Mais nous avons besoin d'un endroit pour stocker nos
tâches pendant que l'application tourne. Nous allons donc créer une "fausse" couche de persistance.

La clé ici est de programmer contre une **interface**. Nous définissons ce que notre couche de persistance *doit faire*,
mais pas *comment* elle le fait.

**`TaskRepository.java` (l'interface, le "contrat")**

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Task;

import java.util.List;
import java.util.Optional;

// L'interface définit les opérations de persistance possibles
public interface TaskRepository {
    Task save(Task task);

    List<Task> findAll();

    Optional<Task> findById(String id);

    void deleteById(String id);
}
```

*`Optional<Task>` est une manière propre en Java de gérer les cas où un objet pourrait ne pas exister (pour éviter
les `NullPointerException`).*

Maintenant, nous créons une **implémentation** de cette interface qui utilisera une simple `Map` en mémoire pour stocker
les tâches.

**`InMemoryTaskRepository.java` (l'implémentation, le "détail")**

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Task;
import org.springframework.stereotype.Repository;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

@Repository // Dit à Spring: "Ceci est un bean de persistance"
public class InMemoryTaskRepository implements TaskRepository {

    private final Map<String, Task> tasks = new ConcurrentHashMap<>();

    @Override
    public Task save(Task task) {
        if (task.getId() == null) {
            task.setId(UUID.randomUUID().toString());
        }
        tasks.put(task.getId(), task);
        return task;
    }

    // ... implémentation des autres méthodes (findAll, findById...)
}
```

L'annotation `@Repository` indique à Spring que cette classe est un composant de la couche d'accès aux données.

Grâce à cela, notre `TaskService` dépend de `TaskRepository` (l'interface), pas de `InMemoryTaskRepository` (
l'implémentation). Si demain, nous voulons passer à MongoDB, nous n'aurons qu'à créer une classe 
`MongoTaskRepository` et
le reste de l'application fonctionnera sans modification !

---

## TP 3 : Implémentation de l'API CRUD Complète

Nous allons maintenant assembler toutes les pièces. L'objectif est de créer une API CRUD entièrement fonctionnelle pour
nos tâches, en utilisant notre persistance en mémoire.

### Étape 1 : Créer le Modèle et les DTOs

1. Créez un package `model`. Dedans, créez la classe `Task` avec les champs `id` (String), `title` (String),
   `description` (String), `completed` (boolean). Utilisez Lombok (`@Data`) pour générer getters, setters, etc.
2. Créez un package `dto`. Dedans, créez les classes `TaskDTO` et `CreateTaskDTO` comme vu précédemment.

### Étape 2 : Créer la Couche de Persistance

1. Créez un package `repository`.
2. Créez l'interface `TaskRepository` avec les méthodes `save`, `findAll`, `findById`, `deleteById`.
3. Créez la classe `InMemoryTaskRepository` qui implémente cette interface. Utilisez une `Map<String, Task>` pour
   stocker les données. Implémentez toutes les méthodes.

### Étape 3 : Créer la Couche de Service

1. Créez un package `service`.
2. Créez la classe `TaskService`. Injectez `TaskRepository` via le constructeur.
3. Implémentez les méthodes pour la logique métier : `getAllTasks()`, `findTaskById(String id)`,
   `createTask(CreateTaskDTO dto)`, `updateTask(String id, TaskDTO dto)`, `deleteTask(String id)`.
4. **Important :** Le service doit gérer la conversion entre les DTOs et l'entité `Task`. Par exemple, `createTask`
   reçoit un `CreateTaskDTO` mais sauvegarde une entité `Task`.

### Étape 4 : Créer la Couche Controller

1. Dans le package `controller`, finalisez la classe `TaskController`.
2. Injectez `TaskService` via le constructeur.
3. Implémentez les 5 endpoints correspondant aux méthodes du service :
    * `GET /api/tasks`
    * `GET /api/tasks/{id}`
    * `POST /api/tasks`
    * `PUT /api/tasks/{id}`
    * `DELETE /api/tasks/{id}`
4. Assurez-vous que le contrôleur reçoit et renvoie des DTOs, pas des entités `Task`.

### Étape 5 : Tester avec Postman / Insomnia / HttpClient

Lancez l'application et utilisez un client API pour tester chaque endpoint :

1. Créez une tâche (POST).
2. Récupérez la liste des tâches et vérifiez que votre nouvelle tâche est là (GET all).
3. Récupérez la tâche par son ID (GET by ID).
4. Mettez-la à jour (PUT).
5. Supprimez-la (DELETE).
6. Vérifiez qu'elle n'est plus dans la liste (GET all).

### Correction TP 3 {collapsible='true'}

#### Étape 1 : Modèle et DTOs

**`model/Task.java`**

```java
package com.example.doitnow.model;

import lombok.Data;

@Data // Génère getters, setters, toString, equals, hashCode
public class Task {
    private String id;
    private String title;
    private String description;
    private boolean completed;
}
```

**`dto/CreateTaskDTO.java`**

```java
package com.example.doitnow.dto;

import lombok.Data;

@Data
public class CreateTaskDTO {
    private String title;
    private String description;
}
```

**`dto/TaskDTO.java`**

```java
package com.example.doitnow.dto;

import lombok.Data;

@Data
public class TaskDTO {
    private String id;
    private String title;
    private String description;
    private boolean completed;
}
```

#### Étape 2 : Couche Persistance

**`repository/TaskRepository.java`**

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Task;

import java.util.List;
import java.util.Optional;

public interface TaskRepository {
    Task save(Task task);

    List<Task> findAll();

    Optional<Task> findById(String id);

    void deleteById(String id);
}
```

**`repository/InMemoryTaskRepository.java`**

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Task;
import org.springframework.stereotype.Repository;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

@Repository
public class InMemoryTaskRepository implements TaskRepository {

    private final Map<String, Task> tasks = new ConcurrentHashMap<>();

    @Override
    public Task save(Task task) {
        if (task.getId() == null || task.getId().isEmpty()) {
            task.setId(UUID.randomUUID().toString());
        }
        tasks.put(task.getId(), task);
        return task;
    }

    @Override
    public List<Task> findAll() {
        return new ArrayList<>(tasks.values());
    }

    @Override
    public Optional<Task> findById(String id) {
        return Optional.ofNullable(tasks.get(id));
    }

    @Override
    public void deleteById(String id) {
        tasks.remove(id);
    }
}
```

#### Étape 3 : Couche Service (avec conversion DTO <-> Entité)

**`service/TaskService.java`**

```java
package com.example.doitnow.service;

import com.example.doitnow.dto.CreateTaskDTO;
import com.example.doitnow.dto.TaskDTO;
import com.example.doitnow.model.Task;
import com.example.doitnow.repository.TaskRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class TaskService {

    private final TaskRepository taskRepository;

    public TaskService(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }

    public List<TaskDTO> getAllTasks() {
        return taskRepository.findAll().stream()
                .map(this::convertToDTO)
                .collect(Collectors.toList());
    }

    public TaskDTO findTaskById(String id) {
        // Nous verrons la gestion d'erreur au prochain module
        return taskRepository.findById(id)
                .map(this::convertToDTO)
                .orElse(null);
    }

    public TaskDTO createTask(CreateTaskDTO createTaskDTO) {
        Task task = new Task();
        task.setTitle(createTaskDTO.getTitle());
        task.setDescription(createTaskDTO.getDescription());
        task.setCompleted(false); // Par défaut

        Task savedTask = taskRepository.save(task);
        return convertToDTO(savedTask);
    }

    public TaskDTO updateTask(String id, TaskDTO taskDTO) {
        // Ici, on suppose que le client envoie l'objet complet
        Task task = convertToEntity(taskDTO);
        task.setId(id); // Assure que l'ID est le bon
        Task updatedTask = taskRepository.save(task);
        return convertToDTO(updatedTask);
    }

    public void deleteTask(String id) {
        taskRepository.deleteById(id);
    }

    // Méthodes de conversion privées
    private TaskDTO convertToDTO(Task task) {
        TaskDTO dto = new TaskDTO();
        dto.setId(task.getId());
        dto.setTitle(task.getTitle());
        dto.setDescription(task.getDescription());
        dto.setCompleted(task.isCompleted());
        return dto;
    }

    private Task convertToEntity(TaskDTO dto) {
        Task task = new Task();
        task.setId(dto.getId());
        task.setTitle(dto.getTitle());
        task.setDescription(dto.getDescription());
        task.setCompleted(dto.isCompleted());
        return task;
    }
}
```

#### Étape 4 : Couche Controller

**`controller/TaskController.java`**

```java
package com.example.doitnow.controller;

import com.example.doitnow.dto.CreateTaskDTO;
import com.example.doitnow.dto.TaskDTO;
import com.example.doitnow.service.TaskService;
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
    public List<TaskDTO> getAllTasks() {
        return taskService.getAllTasks();
    }

    @GetMapping("/{id}")
    public TaskDTO getTaskById(@PathVariable String id) {
        return taskService.findTaskById(id);
    }

    @PostMapping
    public TaskDTO createTask(@RequestBody CreateTaskDTO createTaskDTO) {
        return taskService.createTask(createTaskDTO);
    }

    @PutMapping("/{id}")
    public TaskDTO updateTask(@PathVariable String id, @RequestBody TaskDTO taskDTO) {
        return taskService.updateTask(id, taskDTO);
    }

    @DeleteMapping("/{id}")
    public void deleteTask(@PathVariable String id) {
        taskService.deleteTask(id);
    }
}
```



---

## Auto-évaluation

<tabs>
<tab title="Questions">

<h3>Questions ouvertes</h3>

2. Pourquoi est-il préférable d'utiliser l'injection de dépendances par constructeur plutôt que de créer des instances avec `new` ?
2.  Expliquez le rôle des DTOs et donnez deux raisons pour lesquelles leur utilisation est une bonne pratique.

<h3>Questions à choix multiple</h3>

3. Quelle annotation est utilisée pour extraire une valeur de l'URL, comme l'ID dans `/api/tasks/{id}` ?
    * a) `@RequestBody`
    * b) `@RequestParam`
    * c) `@PathVariable`
    * d) `@GetMapping`

4. Dans quelle couche de l'architecture la logique métier (ex: "un utilisateur ne peut pas créer plus de 10 tâches par
   jour") devrait-elle être implémentée ?
    * a) Controller
    * b) Service
    * c) Repository
    * d) DTO

5. L'injection de dépendances est une implémentation de quel principe de conception logicielle ?
    * a) L'héritage
    * b) L'encapsulation
    * c) L'inversion de contrôle (IoC)
    * d) Le polymorphisme

</tab>
<tab title="Corrections">
<h3>Réponses aux questions ouvertes</h3>
<ol>
<li>
Utiliser l'injection de dépendances par constructeur est préférable pour plusieurs raisons :
<ul>
<li>
<strong>Découplage :</strong> La classe ne sait pas comment créer ses dépendances, elle exprime juste son besoin. Cela la rend plus indépendante et réutilisable.
</li>
<li>
<strong>Testabilité :</strong> Il devient très facile de fournir des "mocks" (fausses implémentations) des dépendances lors des tests unitaires, permettant d'isoler et de tester la logique de la classe elle-même.
</li>
<li>
<strong>Clarté :</strong> Les dépendances d'une classe sont clairement visibles dans son constructeur.
</li>
</ul>
</li>
<li>
Les DTOs (Data Transfer Objects) sont des objets qui transportent des données entre les différentes couches d'une application, et surtout entre le client et le serveur. C'est une bonne pratique pour deux raisons principales :
<ul>
<li>
<strong>Découplage :</strong> Ils créent une séparation nette entre le modèle de données interne (l'entité de la base de données) et le "contrat" public de l'API. On peut modifier l'un sans impacter l'autre.
</li>
<li>
<strong>Sécurité et Efficacité :</strong> Ils permettent de contrôler précisément quelles données sont exposées au client (on peut masquer des champs sensibles comme des mots de passe) et quelles données sont attendues (on peut avoir un DTO pour la création différent de celui pour la mise à jour).
</li>
</ul>
</li>
</ol>
<h3>Réponses aux QCM</h3>
<ol start="3">
<li>
<p>
c) <code>@PathVariable</code>
</p>
</li>
<li>
<p>
b) Service
</p>
</li>
<li>
<p>
c) L'inversion de contrôle (IoC)
</p>
</li>
</ol>
</tab>
</tabs>

---

## Conclusion

Bravo ! Ce fut un module intense, mais regardez ce que vous avez accompli. Vous avez construit une API REST entièrement
fonctionnelle, structurée de manière professionnelle en trois couches distinctes. Vous avez mis en pratique des concepts
fondamentaux comme l'injection de dépendances et l'utilisation de DTOs, des compétences essentielles pour tout
développeur back-end moderne.

Notre application "vit", même si sa mémoire est volatile. Cependant, notre code a encore quelques faiblesses. Que se
passe-t-il si un utilisateur essaie de créer une tâche sans titre ? Ou de récupérer une tâche qui n'existe pas ? Pour
l'instant, notre application risque de planter ou de retourner des erreurs peu claires.

Dans le prochain module, nous allons la rendre beaucoup plus robuste en ajoutant la validation des données et une
gestion centralisée et propre des erreurs.

## Questions Techniques pour l'Examen CDA

1. **Qu'est-ce que l'Inversion de Contrôle (IoC) ?**
   > C'est un principe de conception où le contrôle du flux d'une application est inversé. Au lieu que le code de
   l'application appelle des bibliothèques pour créer des objets, c'est un conteneur (le contexte Spring) qui est
   responsable de créer, configurer et lier les objets (les "beans"). L'injection de dépendances est la manière la plus
   courante de mettre en œuvre l'IoC.

2. **Quelle est la différence entre `@Service`, `@Repository` et `@Component` ?**
   > Fonctionnellement, dans les versions modernes de Spring, elles sont très similaires : toutes marquent une classe
   comme un bean géré par Spring. Cependant, elles ont une valeur sémantique. `@Service` est pour la couche métier,
   `@Repository` pour la couche d'accès aux données (et active la traduction des exceptions de persistance), et
   `@Component` est une annotation générique pour tout autre bean. Utiliser la bonne annotation aide à mieux comprendre
   l'architecture.

3. **Pourquoi utiliser une interface pour la couche Repository ?**
   > Pour respecter le principe de "programmation orientée interface". Cela découple la couche métier de
   l'implémentation de la persistance. Le service ne dépend que du "contrat" (l'interface), pas de la manière dont les
   données sont stockées. Cela rend l'application plus flexible (on peut changer de base de données en changeant juste
   l'implémentation) et plus facile à tester (on peut fournir un mock de l'interface).

4. **À quoi sert l'annotation `@RequestBody` ?**
   > Elle indique à Spring de lier le corps de la requête HTTP (généralement du JSON ou du XML) à un objet Java passé en
   paramètre de la méthode du contrôleur. Spring utilise des convertisseurs (comme Jackson pour le JSON) pour effectuer
   cette désérialisation automatiquement.

5. **Quelle est la différence entre `@RequestMapping`, `@GetMapping` et `@PostMapping` ?**
   > `@RequestMapping` est une annotation générique qui peut mapper n'importe quel type de requête HTTP. On peut
   spécifier la méthode avec `method = RequestMethod.GET`. `@GetMapping` et `@PostMapping` sont des raccourcis
   spécialisés pour les requêtes `GET` et `POST` respectivement. Ils rendent le code plus lisible et concis.
   `@GetMapping` est l'équivalent de `@RequestMapping(method = RequestMethod.GET)`.

## Suggestions de Projets pour Pratiquer

1. **API "Liste de Courses" (Débutant)**
    * **Description :** Créez une API CRUD complète pour gérer une liste de courses. La ressource sera `ShoppingItem` (
      avec des champs comme `name`, `quantity`, `isBought`).
    * **Piste Technique :** Suivez exactement la même structure que le TP 3 (3 couches, DTOs, persistance en mémoire).
      C'est un excellent exercice pour refaire les étapes et consolider vos acquis.

2. **API "Carnet d'adresses" (Intermédiaire)**
    * **Description :** Créez une API pour gérer des contacts. La ressource `Contact` pourrait avoir des champs
      `firstName`, `lastName`, `email`, `phoneNumber`.
    * **Piste Technique :** Appliquez l'architecture en 3 couches. Ajoutez un peu de logique métier dans le service, par
      exemple : une méthode `findByLastName(String lastName)` qui filtre la liste des contacts. Vous devrez ajouter
      cette nouvelle méthode dans l'interface `ContactRepository` et l'implémenter.