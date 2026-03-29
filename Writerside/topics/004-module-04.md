# Module 4 : Validation des Données et Gestion Centralisée des Erreurs

Nous avons une API fonctionnelle, c'est une excellente nouvelle ! Mais pour l'instant, elle est un peu trop...
confiante. Elle fait aveuglément confiance à tout ce que le client lui envoie. Que se passe-t-il si un utilisateur
essaie de créer une tâche sans titre ? Ou s'il demande une tâche avec un ID qui n'existe pas ? Actuellement, notre
application pourrait se comporter de manière imprévisible, renvoyer des erreurs cryptiques ou même planter.

Une API professionnelle doit être robuste. Elle doit être comme le videur d'une boîte de nuit très sélecte.

1. **Le videur vérifie les invitations à l'entrée (Validation) :** Il s'assure que seules les personnes qui respectent
   les règles (données valides) peuvent entrer.
2. **Si un problème survient à l'intérieur, la sécurité intervient calmement (Gestion des Erreurs) :** Elle ne met pas
   le feu au bâtiment. Elle gère la situation de manière professionnelle et donne des instructions claires.

Dans ce module, nous allons apprendre à notre API à se comporter comme ce videur et cette équipe de sécurité. Nous
allons valider les données entrantes et mettre en place un système centralisé pour fournir des réponses d'erreur claires
et cohérentes à nos utilisateurs.

## Objectifs Pédagogiques

À l'issue de ce module, vous serez capable de :

* **Sécuriser** l'application contre les données invalides en utilisant les annotations de validation.
* **Fournir** des retours d'erreur clairs et standardisés au client de l'API.
* **Créer** et **utiliser** des exceptions métiers personnalisées pour gérer les cas d'erreur spécifiques à votre
  application.
* **Centraliser** la gestion des exceptions avec `@ControllerAdvice` pour éviter la duplication de code.

## Notions Abordées et Compétences REAC

Ce module est crucial pour construire des applications fiables et maintenables.

* **Bean Validation :** Utilisation de `spring-boot-starter-validation`.
* **Annotations de validation :** `@Valid`, `@NotBlank`, `@Size`, `@NotNull`, etc.
* **Exceptions personnalisées :** Créer ses propres classes d'exception pour représenter des erreurs métier.
* **Gestion globale des exceptions :** Le duo `@ControllerAdvice` et `@ExceptionHandler`.
* **ResponseEntity :** Contrôler finement la réponse HTTP (statut, headers, corps).

Ces notions sont essentielles pour la robustesse de l'application, une compétence clé du REAC :

* **CCP 3 - Concevoir et développer une application multicouche répartie :** La gestion des erreurs et la validation
  font partie intégrante du contrat d'une API et sont des aspects fondamentaux d'une application de qualité
  professionnelle. Une API qui ne gère pas correctement ses erreurs n'est pas une API fiable.

---

## 1. Validation des Données : Ne Faites Jamais Confiance au Client

La règle numéro un en développement back-end est : **Ne jamais faire confiance aux données qui viennent du client.**
Toujours les valider.

**Analogie :** Imaginez que vous remplissez un formulaire d'inscription en ligne. Si le champ "email" est obligatoire,
le site vous empêche de soumettre le formulaire tant que vous ne l'avez pas rempli. Nous allons faire la même chose,
mais au niveau de l'API.

Spring Boot s'intègre parfaitement avec la spécification "Bean Validation", qui nous permet d'ajouter des règles de
validation directement sur nos DTOs avec des annotations.

<procedure title="Mise en place de la validation">
    <step>
        <b>Ajouter la dépendance</b>
        <p>
        Assurez-vous que votre <code>pom.xml</code> contient la dépendance <code>spring-boot-starter-validation</code>. Spring Initializr l'inclut souvent par défaut lorsque vous ajoutez Spring Web.
        </p>

```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
```

</step>
<step>
        <b>Annoter le DTO</b>
        <p>
        Ajoutez des annotations de validation sur les champs de votre <code>CreateTaskDTO</code>.
        </p>

```java
        package com.example.doitnow.dto;

        import jakarta.validation.constraints.NotBlank;
        import jakarta.validation.constraints.Size;
        import lombok.Data;
        
        @Data
        public class CreateTaskDTO {
        
            @NotBlank(message = "Le titre ne peut pas être vide.")
            @Size(min = 3, max = 100, message = "Le titre doit contenir entre 3 et 100 caractères.")
            private String title;
        
            @Size(max = 500, message = "La description ne peut pas dépasser 500 caractères.")
            private String description;
        }
```
</step>
<step>
        <b>Activer la validation dans le Controller</b>
        <p>
        Ajoutez l'annotation <code>@Valid</code> devant le paramètre <code>@RequestBody</code> dans la méthode de votre contrôleur.
        </p>

```java
        // Dans TaskController.java
        import jakarta.validation.Valid;

        // ...

        @PostMapping
        public TaskDTO createTask(@Valid @RequestBody CreateTaskDTO createTaskDTO) {
            return taskService.createTask(createTaskDTO);
        }
```
</step>

</procedure>

**Comment ça marche ?**
Quand Spring voit `@Valid`, il déclenche le validateur sur l'objet `createTaskDTO`. Si une des règles (`@NotBlank`,
`@Size`...) n'est pas respectée, il lève une exception `MethodArgumentNotValidException` **avant même que le code de
votre méthode ne soit exécuté**. Votre logique métier est ainsi protégée des données invalides.

### Exercice 1 : Ajouter une validation sur la mise à jour

Modifiez le `TaskDTO` pour que le champ `title` soit également non-vide lors d'une mise à jour. Appliquez ensuite la
validation dans la méthode `updateTask` du `TaskController`.

#### Correction exercice 1 {collapsible='true'}

1. **Annoter `TaskDTO.java`**

   ```java
   package com.example.doitnow.dto;

   import jakarta.validation.constraints.NotBlank;
   import jakarta.validation.constraints.NotNull;
   import lombok.Data;
   
   @Data
   public class TaskDTO {
   
       private String id;
   
       @NotBlank(message = "Le titre ne peut pas être vide.")
       private String title;
   
       private String description;
   
       @NotNull(message = "Le statut 'completed' est obligatoire.")
       private boolean completed;
   }
   ```
   *Note : On utilise `@NotNull` pour un booléen, car il ne peut pas être "blanc".*

2. **Modifier `TaskController.java`**

   ```java
   // Dans TaskController.java
   @PutMapping("/{id}")
   public TaskDTO updateTask(
       @PathVariable String id, 
       @Valid @RequestBody TaskDTO taskDTO
   ) {
       return taskService.updateTask(id, taskDTO);
   }
   ```

---

## 2. Exceptions Métiers Personnalisées : Donner un Sens aux Erreurs

Que se passe-t-il dans notre `TaskService` si on cherche une tâche qui n'existe pas ?

```java
public TaskDTO findTaskById(String id) {
    return taskRepository.findById(id)
            .map(this::convertToDTO)
            .orElse(null); // Aïe, on retourne null !
}
```

Retourner `null` est une mauvaise pratique. Le contrôleur va renvoyer une réponse HTTP `200 OK` avec un corps vide. Le
client de l'API ne saura pas si la tâche n'existe pas ou si elle est simplement vide. Il nous faut un moyen plus
explicite de signaler l'erreur.

**Analogie :** Quand vous appelez un numéro de téléphone qui n'existe pas, vous n'entendez pas le silence. Vous entendez
un message clair : "Le numéro que vous avez demandé n'est pas attribué". C'est ce que nous allons faire en créant une
exception personnalisée.

Créons une exception `ResourceNotFoundException`.

```java
package com.example.doitnow.exception;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

// Cette annotation fait que Spring Boot renvoie un statut 404
// si cette exception n'est pas gérée ailleurs.
@ResponseStatus(value = HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException {

    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

<br/>

> **Bonne pratique :** En général, dans une application Spring, on préfère utiliser des exceptions qui héritent de
`RuntimeException` (unchecked exceptions). Cela évite de devoir les déclarer avec `throws` partout et alourdir le code.

Maintenant, modifions notre service pour utiliser cette exception.

```java
// Dans TaskService.java

import com.example.doitnow.exception.ResourceNotFoundException;

// ...

public TaskDTO findTaskById(String id) {
    Task task = taskRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException(
                    "Tâche non trouvée avec l'ID : " + id
            ));
    return convertToDTO(task);
}
```

C'est beaucoup plus clair ! Le code exprime maintenant son intention : "Trouve la tâche, et si elle n'existe pas, lève
une exception explicite".

---

## 3. Gestion Centralisée des Erreurs : `@ControllerAdvice`

Nous avons deux types d'erreurs :

1. `MethodArgumentNotValidException` pour la validation.
2. `ResourceNotFoundException` pour les ressources non trouvées.

Pour l'instant, Spring les gère par défaut. Mais les réponses ne sont pas forcément dans le format que nous souhaitons.
Nous voulons un format d'erreur JSON standardisé pour **toutes** les erreurs de notre API.

**Analogie :** Imaginez un hôpital. Au lieu que chaque service (cardiologie, pédiatrie...) définisse son propre
protocole d'urgence, il y a un service central des urgences qui gère toutes les arrivées critiques de manière
standardisée. C'est le rôle du `@ControllerAdvice`.

Un `@ControllerAdvice` est une classe spéciale qui intercepte les exceptions lancées par n'importe quel
`@RestController` de l'application.

<procedure title="Création du gestionnaire d'exceptions global">
    <step>
        Créez un package <code>exception</code>.
    </step>
    <step>
        Créez une classe <code>GlobalExceptionHandler</code>.

```java
        package com.example.doitnow.exception;
        
        import org.springframework.http.HttpStatus;
        import org.springframework.http.ResponseEntity;
        import org.springframework.validation.FieldError;
        import org.springframework.web.bind.MethodArgumentNotValidException;
        import org.springframework.web.bind.annotation.ControllerAdvice;
        import org.springframework.web.bind.annotation.ExceptionHandler;
        import org.springframework.web.bind.annotation.ResponseStatus;
        
        import java.util.HashMap;
        import java.util.Map;
        
        @ControllerAdvice
        public class GlobalExceptionHandler {
        
            @ExceptionHandler(ResourceNotFoundException.class)
            public ResponseEntity<Object> handleResourceNotFoundException(
                ResourceNotFoundException ex
            ) {
                Map<String, Object> body = new HashMap<>();
                body.put("message", ex.getMessage());
                return new ResponseEntity<>(body, HttpStatus.NOT_FOUND);
            }
        
            @ExceptionHandler(MethodArgumentNotValidException.class)
            @ResponseStatus(HttpStatus.BAD_REQUEST)
            public Map<String, String> handleValidationExceptions(
                MethodArgumentNotValidException ex
            ) {
                Map<String, String> errors = new HashMap<>();
                ex.getBindingResult().getAllErrors().forEach((error) -> {
                    String fieldName = ((FieldError) error).getField();
                    String errorMessage = error.getDefaultMessage();
                    errors.put(fieldName, errorMessage);
                });
                return errors;
            }
        }
```
    
</step>

</procedure>

**Explication :**

* `@ControllerAdvice` : Transforme cette classe en un composant global de gestion d'erreurs.
* `@ExceptionHandler(...)` : Déclare qu'une méthode est responsable de la gestion d'un type d'exception spécifique.
* `handleResourceNotFoundException` : Quand une `ResourceNotFoundException` est levée, cette méthode est appelée. Elle
  construit une `ResponseEntity` propre avec le statut `404 NOT_FOUND` et un message JSON.
* `handleValidationExceptions` : Quand une `MethodArgumentNotValidException` est levée, cette méthode extrait chaque
  erreur de validation et construit une `Map` (qui sera convertie en JSON) associant chaque champ erroné à son message
  d'erreur.

Voici le flux d'exécution :

```plantuml
@startuml
title Flux de gestion d'une exception

actor Client
participant TaskController
participant TaskService
participant GlobalExceptionHandler

Client -> TaskController: GET /api/tasks/id_inexistant
activate TaskController

TaskController -> TaskService: findTaskById("id_inexistant")
activate TaskService

TaskService -->> TaskService: lève ResourceNotFoundException
deactivate TaskService
' L'exception remonte la pile d'appels
TaskController -->> GlobalExceptionHandler: intercepte ResourceNotFoundException
deactivate TaskController
activate GlobalExceptionHandler

GlobalExceptionHandler -> GlobalExceptionHandler: handleResourceNotFoundException()
GlobalExceptionHandler --> Client: ResponseEntity(404, {message: "..."})
deactivate GlobalExceptionHandler

@enduml
```

---

## TP 4 : Rendre l'API du Gestionnaire de Tâches Robuste

Mettons tout cela en pratique pour rendre notre API à l'épreuve des balles.

### Étape 1 : Ajouter la validation sur les DTOs

1. Assurez-vous d'avoir la dépendance `spring-boot-starter-validation` dans votre `pom.xml`.
2. Ajoutez des annotations de validation sur `CreateTaskDTO` et `TaskDTO` comme vu dans l'exemple (titre non vide,
   taille min/max).
3. Activez la validation avec `@Valid` dans les méthodes `createTask` et `updateTask` de `TaskController`.

### Étape 2 : Utiliser l'exception personnalisée

1. Créez la classe `ResourceNotFoundException` dans un package `exception`.
2. Modifiez toutes les méthodes du `TaskService` qui opèrent sur un ID spécifique (`findTaskById`, `updateTask`,
   `deleteTask`) pour qu'elles lèvent une `ResourceNotFoundException` si la tâche n'est pas trouvée.
    * **Conseil pour `updateTask` et `deleteTask` :** Commencez par vérifier que la tâche existe avec `findById` avant
      de tenter de la modifier ou de la supprimer.

### Étape 3 : Implémenter le gestionnaire global

1. Créez la classe `GlobalExceptionHandler` dans le package `exception`.
2. Ajoutez les deux méthodes `handleResourceNotFoundException` et `handleValidationExceptions` comme montré dans
   l'exemple.

### Étape 4 : Tester les cas d'erreur

Lancez l'application et utilisez Postman/Insomnia pour tester les "chemins tristes" (sad paths) :

1. **Validation :** Essayez de créer une tâche avec un titre vide (`""`) ou juste un espace. Essayez avec un titre trop
   long. Vérifiez que vous recevez bien un statut `400 Bad Request` et un JSON listant les erreurs.
2. **Ressource non trouvée :** Essayez de récupérer, mettre à jour ou supprimer une tâche avec un UUID qui n'existe pas.
   Vérifiez que vous recevez bien un statut `404 Not Found` et le message d'erreur JSON correspondant.

### Correction TP 4 {collapsible='true'}

#### Étape 1 : Validation

Le code pour cette étape est identique à celui présenté dans la section 1 et l'exercice 1 du module.

#### Étape 2 : Modification du `TaskService`

```java
// Dans TaskService.java

public TaskDTO findTaskById(String id) {
    Task task = taskRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Tâche non trouvée avec l'ID : " + id));
    return convertToDTO(task);
}

public TaskDTO updateTask(String id, TaskDTO taskDTO) {
    // 1. Vérifier que la tâche existe
    taskRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Tâche non trouvée avec l'ID : " + id));

    // 2. Mettre à jour
    Task taskToUpdate = convertToEntity(taskDTO);
    taskToUpdate.setId(id); // On s'assure de garder le bon ID
    Task updatedTask = taskRepository.save(taskToUpdate);
    return convertToDTO(updatedTask);
}

public void deleteTask(String id) {
    // 1. Vérifier que la tâche existe avant de supprimer
    Task task = taskRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Tâche non trouvée avec l'ID : " + id));

    // 2. Supprimer
    taskRepository.deleteById(task.getId());
}
```

#### Étape 3 : Gestionnaire Global

Le code pour cette étape est identique à celui présenté dans la section 3 du module.

#### Étape 4 : Résultats des Tests

* **Requête `POST /api/tasks` avec `{"title": ""}`**
    * **Réponse attendue :** Statut `400 Bad Request`
    * **Corps attendu :**
      ```json
      {
          "title": "Le titre ne peut pas être vide."
      }
      ```

* **Requête `GET /api/tasks/un-id-bidon`**
    * **Réponse attendue :** Statut `404 Not Found`
    * **Corps attendu :**
      ```json
      {
          "message": "Tâche non trouvée avec l'ID : un-id-bidon"
      }
      ```

---

## Auto-évaluation

<tabs>
<tab title="Questions">

<h3>Questions ouvertes</h3>

1.  Pourquoi est-il important de centraliser la gestion des exceptions avec `@ControllerAdvice` plutôt que de gérer les exceptions dans chaque méthode de contrôleur ?
2.  Quelle est la différence de sémantique entre une erreur `400 Bad Request` et une erreur `404 Not Found` ? Donnez un exemple pour chacune dans le contexte de notre API.

<h3>Questions à choix multiple</h3>

3. Quelle annotation active la validation d'un objet passé dans le corps d'une requête ?
    * a) `@Valid`
    * b) `@Validated`
    * c) `@RequestBody`
    * d) `@ExceptionHandler`

4. Lorsqu'une règle de validation (ex: `@NotBlank`) échoue sur un objet annoté avec `@Valid`, quelle exception est levée
   par Spring ?
    * a) `ValidationException`
    * b) `IllegalArgumentException`
    * c) `ResourceNotFoundException`
    * d) `MethodArgumentNotValidException`

5. Quel est le principal avantage de créer une exception personnalisée comme `ResourceNotFoundException` ?
    * a) Elle est plus performante qu'une exception standard.
    * b) Elle porte une signification métier claire et peut être gérée spécifiquement.
    * c) Elle permet d'éviter complètement les `try-catch`.
    * d) Elle est obligatoire pour utiliser `@ControllerAdvice`.

</tab>
<tab title="Corrections">
<h3>Réponses aux questions ouvertes</h3>
<ol>
<li>
Centraliser la gestion des exceptions avec <code>@ControllerAdvice</code> respecte le principe DRY (Don't Repeat Yourself). Cela évite d'avoir des blocs <code>try-catch</code> redondants dans chaque méthode de contrôleur. Surtout, cela garantit que le format des réponses d'erreur est <strong>cohérent</strong> sur toute l'application, ce qui est essentiel pour les clients de l'API. C'est un point unique de modification si on décide de changer le format des erreurs.
</li>
<li>
<ul>
<li>
<strong>400 Bad Request :</strong> L'erreur vient du client. La requête est mal formée ou contient des données invalides. Le client ne doit pas renvoyer la même requête sans la modifier. <strong>Exemple :</strong> Essayer de créer une tâche avec un titre vide.
</li>
<li>
<strong>404 Not Found :</strong> Le serveur n'a pas pu trouver la ressource demandée à l'URL spécifiée. La syntaxe de la requête est correcte, mais la ressource ciblée n'existe pas. <strong>Exemple :</strong> Essayer de récupérer une tâche avec un ID qui n'est pas dans la base de données.
</li>
</ul>
</li>
</ol>
<h3>Réponses aux QCM</h3>
<ol start="3">
<li>
<p>
a) <code>@Valid</code>
</p>
</li>
<li>
<p>
d) <code>MethodArgumentNotValidException</code>
</p>
</li>
<li>
<p>
b) Elle porte une signification métier claire et peut être gérée spécifiquement.
</p>
</li>
</ol>
</tab>
</tabs>

---

## Conclusion

Félicitations ! Votre API n'est plus une simple application qui fonctionne "quand tout va bien". Elle est devenue une
application **robuste** et **professionnelle**. Elle sait se défendre contre les données incorrectes, et lorsqu'une
erreur survient, elle communique de manière claire et prévisible avec ses clients.

Vous avez appris à utiliser des outils puissants de l'écosystème Spring pour la validation et la gestion d'erreurs, des
compétences qui sont absolument non négociables dans le monde du développement back-end.

Maintenant que notre API est solide et fiable, il est temps de s'attaquer à un autre pilier fondamental : la sécurité.
Comment s'assurer que seuls les utilisateurs authentifiés peuvent accéder à leurs données ? C'est ce que nous verrons
dans le prochain module en explorant Spring Security et les JWT.

## Questions Techniques pour l'Examen CDA

1. **Quel est le rôle de `@ControllerAdvice` et comment fonctionne-t-il ?**
   > `@ControllerAdvice` est une annotation qui permet de créer un composant global pour intercepter et gérer les
   exceptions levées par les contrôleurs de l'application. Il fonctionne comme un intercepteur : lorsqu'une exception
   non gérée remonte d'un contrôleur, Spring vérifie si un bean `@ControllerAdvice` possède une méthode annotée avec
   `@ExceptionHandler` capable de la traiter. Si c'est le cas, cette méthode est exécutée pour formater la réponse
   d'erreur.

2. **Comment peut-on retourner un code de statut HTTP spécifique depuis une méthode de gestion d'exception ?**
   > Il y a deux manières principales. La première est de faire retourner à la méthode un objet `ResponseEntity`, qui
   permet de spécifier le corps, les headers et le statut HTTP. La seconde est d'annoter la méthode avec
   `@ResponseStatus(HttpStatus.VOTRE_STATUT)`, ce qui fixe le statut de la réponse, la méthode pouvant alors simplement
   retourner l'objet du corps.

3. **Pourquoi est-il important de formater les erreurs de validation pour le client ?**
   > Le message d'erreur par défaut de Spring pour la `MethodArgumentNotValidException` est très verbeux et complexe,
   conçu pour le débogage côté serveur. Pour le client (ex: une application front-end), il est crucial de fournir une
   réponse simple et structurée (comme un JSON `champ -> message d'erreur`). Cela permet à l'interface utilisateur d'
   afficher facilement les messages d'erreur à côté des champs de formulaire correspondants, améliorant ainsi grandement
   l'expérience utilisateur.

4. **Quelle est la différence entre une exception "checked" et "unchecked" en Java, et pourquoi Spring favorise-t-il
   les "unchecked" ?**
   > * **Checked Exceptions** (héritent de `Exception`) doivent être soit capturées avec un `try-catch`, soit déclarées
       avec `throws` dans la signature de la méthode. Elles représentent des erreurs récupérables (ex:
       `FileNotFoundException`).
   > * **Unchecked Exceptions** (héritent de `RuntimeException`) n'ont pas cette contrainte.
       > Spring favorise les exceptions unchecked car la plupart des erreurs dans une application multi-couches (ex:
       erreur de base de données) sont souvent irrécupérables à un haut niveau. Forcer la déclaration avec `throws` à
       travers toutes les couches (du repository au contrôleur) crée un couplage fort et alourdit le code sans réelle
       valeur ajoutée.

## Suggestions de Projets pour Pratiquer

1. **API "Liste de Courses" - Robustesse (Débutant)**
    * **Description :** Reprenez le projet "Liste de Courses".
    * **Piste Technique :** Ajoutez des validations : le nom de l'article ne doit pas être vide, la quantité doit être
      un nombre positif (`@Min(1)`). Implémentez la `ResourceNotFoundException` et un `GlobalExceptionHandler`. Testez
      les cas d'erreur.

2. **API "Carnet d'adresses" - Validation Avancée (Intermédiaire)**
    * **Description :** Reprenez le projet "Carnet d'adresses".
    * **Piste Technique :** En plus des validations de base (`@NotBlank`), ajoutez des validations plus complexes sur
      les DTOs :
        * Pour l'email, utilisez l'annotation `@Email`.
        * Pour le numéro de téléphone, utilisez une expression régulière avec l'annotation `@Pattern(regexp="...")` pour
          valider un format français (ex: `^0[1-9]([ .-]?[0-9]{2}){4}$`).
        * Implémentez la gestion d'erreurs pour ces nouvelles validations.