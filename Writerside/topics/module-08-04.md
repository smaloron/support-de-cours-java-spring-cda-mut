# Initialisation des Données et Gestion d'Erreurs MongoDB

## Introduction

Votre application est presque prête pour la production. Mais deux
sujets importants restent à traiter : comment pré-remplir la base de
données avec des données de démonstration au démarrage, et comment
gérer proprement les erreurs spécifiques à MongoDB ?

Imaginez que vous ouvriez un nouveau restaurant. Avant le jour
d'ouverture, vous ne laissez pas la cuisine complètement vide : vous
préparez quelques plats de démonstration pour les photos du menu, vous
remplissez les étagères avec les ingrédients de base. Et vous prévoyez
aussi comment réagir si un client commande un plat qui n'existe plus
(rupture de stock) : vous ne lui envoyez pas une erreur technique
incompréhensible, vous lui proposez une alternative avec un message
clair. C'est exactement ce que nous allons faire dans cette partie.

## Seeding : pré-remplir la base au démarrage

Avez-vous déjà installé un logiciel qui, au premier lancement, vous
accueille avec des données d'exemple pour vous montrer comment il
fonctionne ? C'est le principe du « seeding » (littéralement
« ensemencement ») : injecter des données de démonstration dans la
base au démarrage de l'application.

En développement, c'est extrêmement utile : au lieu de devoir créer
manuellement des utilisateurs et des tâches après chaque remise à zéro
de la base, les données sont là automatiquement. Spring Boot fournit un
mécanisme simple pour cela : le `CommandLineRunner`, un composant qui
s'exécute automatiquement au lancement de l'application, juste après
que tout est initialisé.

Le point crucial est le **seeding conditionnel** : on ne veut
pré-remplir la base que si elle est vide. Sinon, à chaque redémarrage,
on dupliquerait les données.

#### Exemple pratique : le DataInitializer {id="exemple-pratique-data-initializer"}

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
        // Ne seeder que si la base est vide
        if (userRepository.count() > 0) {
            System.out.println(
                "Base déjà initialisée. "
                + "Seeding ignoré.");
            return;
        }

        System.out.println(
            "Initialisation des données "
            + "de démonstration...");

        // Créer un utilisateur admin
        User admin = new User();
        admin.setEmail("admin@doitnow.com");
        admin.setPassword(
            passwordEncoder.encode("admin123"));
        admin = userRepository.save(admin);

        // Créer des tâches variées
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
                List.of("déploiement", "production"),
                LocalDate.now().minusDays(3),
                true, admin.getId()),
            createTask(
                "Revoir les pull requests",
                "3 PR en attente",
                Priority.MEDIUM,
                List.of("code-review", "technique"),
                LocalDate.now().plusDays(1),
                true, admin.getId()),
            createTask(
                "Commander les fournitures",
                "Post-it, marqueurs",
                Priority.LOW,
                List.of("admin", "bureau"),
                LocalDate.now().plusDays(10),
                false, admin.getId())
        );

        taskRepository.saveAll(tasks);
        System.out.println(
            tasks.size()
            + " tâches de démonstration créées "
            + "pour " + admin.getEmail());
    }

    private Task createTask(
            String title, String description,
            Priority priority, List<String> tags,
            LocalDate dueDate, boolean completed,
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

```plantuml
@startuml
skinparam defaultTextAlignment center

start
:Application Spring Boot démarre;
:DataInitializer.run() est appelé;

if (userRepository.count() > 0 ?) then (oui)
  :Afficher "Base déjà initialisée";
  :Seeding ignoré;
else (non)
  :Créer l'utilisateur admin;
  :Créer 8 tâches variées;
  :Sauvegarder avec saveAll();
  :Afficher le nombre de tâches créées;
endif

:Application prête à recevoir
des requêtes;
stop

@enduml
```

Remarquez plusieurs bonnes pratiques dans ce code :

* Le **seeding conditionnel** : `if (userRepository.count() > 0)` évite
  de dupliquer les données à chaque redémarrage.
* Les **tâches variées** : différentes priorités, différents tags,
  certaines en retard (`minusDays`), certaines complétées. Cela permet
  de tester tous les endpoints, y compris `/overdue` et `/stats`.
* La **méthode utilitaire** `createTask` : évite la duplication de code
  pour la création des tâches.

#### Exercice 7

Créez le `DataInitializer` pour votre application.

**Consignes :**

1. Créez la classe `DataInitializer` dans le package `config`.
2. Implémentez `CommandLineRunner` avec un seeding conditionnel.
3. Insérez un utilisateur admin et au moins 8 tâches variées.
4. Testez : démarrez l'application et vérifiez dans MongoDB Compass
   que les données sont présentes. Redémarrez et vérifiez qu'elles ne
   sont **pas** dupliquées.

##### Correction exercice 7 {collapsible="true"}

Reportez-vous au code complet de l'exemple pratique ci-dessus.

**Vérification :**

1. Premier démarrage : la console affiche « 8 tâches de démonstration
   créées pour admin@doitnow.com ».
2. MongoDB Compass montre 1 document dans `users` et 8 dans `tasks`.
3. Deuxième démarrage : la console affiche « Base déjà initialisée.
   Seeding ignoré. »
4. MongoDB Compass montre toujours 1 document dans `users` et 8 dans
   `tasks` (pas de doublons).

---

## Gestion de `DuplicateKeyException`

Que se passe-t-il quand quelqu'un tente de s'inscrire avec un email
déjà utilisé ? Rappelez-vous : dans le module précédent, nous avons
mis `@Indexed(unique = true)` sur le champ `email` de `User`. Si
MongoDB détecte un doublon, elle lève une `DuplicateKeyException`. Sans
traitement, le client reçoit une erreur 500 avec une stacktrace
incompréhensible.

C'est un problème classique en production : une erreur technique côté
serveur ne doit jamais être exposée telle quelle au client. Il faut
la transformer en une réponse HTTP claire et exploitable.

#### Exemple pratique : gérer les doublons {id="exemple-pratique-duplicate-key"}

Ajoutons un handler dans notre `GlobalExceptionHandler` existant :

```java
import org.springframework.dao
    .DuplicateKeyException;

@ExceptionHandler(DuplicateKeyException.class)
public ResponseEntity<Map<String, String>>
        handleDuplicateKey(
            DuplicateKeyException ex) {
    Map<String, String> error = new HashMap<>();
    error.put("error", "Conflit");
    error.put("message",
        "Un enregistrement avec cette valeur "
        + "unique existe déjà. Vérifiez que "
        + "l'email n'est pas déjà utilisé.");
    return ResponseEntity
        .status(HttpStatus.CONFLICT)
        .body(error);
}
```

Résultat : au lieu d'une stacktrace 500, le client reçoit une réponse
propre **409 Conflict** :

```json
{
  "error": "Conflit",
  "message": "Un enregistrement avec cette valeur unique existe déjà. Vérifiez que l'email n'est pas déjà utilisé."
}
```

Le code HTTP **409 Conflict** est le statut sémantiquement correct pour
indiquer que la requête ne peut pas être traitée en raison d'un conflit
avec l'état actuel de la ressource. C'est bien plus informatif qu'un
500 générique.

#### Exercice 8

Ajoutez la gestion des doublons dans votre application.

**Consignes :**

1. Ajoutez le handler `DuplicateKeyException` dans votre
   `GlobalExceptionHandler`.
2. Testez : tentez d'inscrire un utilisateur avec l'email
   `admin@doitnow.com` (créé par le `DataInitializer`) et vérifiez
   que vous recevez une réponse 409 avec un message clair.
3. Vérifiez que les autres erreurs (404, 400) fonctionnent toujours
   normalement.

##### Correction exercice 8 {collapsible="true"}

**Dans `GlobalExceptionHandler.java` :**

```java
package com.example.doitnow.exception;

import org.springframework.dao
    .DuplicateKeyException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation
    .ExceptionHandler;
import org.springframework.web.bind.annotation
    .RestControllerAdvice;

import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    // Handler existant pour 404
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

    // Nouveau handler pour 409
    @ExceptionHandler(DuplicateKeyException.class)
    public ResponseEntity<Map<String, String>>
            handleDuplicateKey(
                DuplicateKeyException ex) {
        Map<String, String> error = new HashMap<>();
        error.put("error", "Conflit");
        error.put("message",
            "Un enregistrement avec cette valeur "
            + "unique existe déjà. Vérifiez que "
            + "l'email n'est pas déjà utilisé.");
        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(error);
    }
}
```

**Test avec Postman :**

`POST /api/auth/register` avec le corps :
```json
{
  "email": "admin@doitnow.com",
  "password": "test123"
}
```

Réponse attendue : **409 Conflict** avec le message d'erreur.

## Exercice final

Votre application doit être prête pour une démonstration complète
devant le client. Il faut qu'elle démarre avec des données réalistes
et qu'elle gère élégamment les cas d'erreur.

**Consignes :**

1. Créez un `DataInitializer` qui insère deux utilisateurs (un admin
   et un utilisateur standard) avec au moins 5 tâches chacun.
2. Variez les priorités, les tags, les dates d'échéance et les statuts
   (certaines complétées, certaines en retard).
3. Ajoutez la gestion de `DuplicateKeyException` dans votre
   `GlobalExceptionHandler`.
4. Testez le scénario complet :
   * Démarrez l'application avec une base vide.
   * Vérifiez dans MongoDB Compass que les 2 utilisateurs et les 10+
     tâches sont présentes.
   * Redémarrez : les données ne doivent pas être dupliquées.
   * Tentez d'inscrire un utilisateur avec un email existant : 409.
   * Connectez-vous avec chaque utilisateur et vérifiez que chacun ne
     voit que ses propres tâches.

### Correction exercice final {collapsible="true"}

La correction étend le `DataInitializer` pour créer deux utilisateurs.
Voici les ajouts par rapport à l'exercice 7 :

```java
@Override
public void run(String... args) {
    if (userRepository.count() > 0) {
        System.out.println(
            "Base déjà initialisée.");
        return;
    }

    // Utilisateur admin
    User admin = new User();
    admin.setEmail("admin@doitnow.com");
    admin.setPassword(
        passwordEncoder.encode("admin123"));
    admin = userRepository.save(admin);

    // Utilisateur standard
    User alice = new User();
    alice.setEmail("alice@doitnow.com");
    alice.setPassword(
        passwordEncoder.encode("alice123"));
    alice = userRepository.save(alice);

    // 5 tâches pour admin
    List<Task> adminTasks = List.of(
        createTask("Rapport Q3",
            "Chiffres de vente",
            Priority.HIGH,
            List.of("rapport", "finance"),
            LocalDate.now().plusDays(7),
            false, admin.getId()),
        createTask("Réunion client",
            "Préparer les slides",
            Priority.URGENT,
            List.of("client"),
            LocalDate.now().plusDays(2),
            false, admin.getId()),
        createTask("Bug #42",
            "NullPointerException",
            Priority.HIGH,
            List.of("bug"),
            LocalDate.now().minusDays(1),
            false, admin.getId()),
        createTask("Déployer v2.1",
            "Checklist de déploiement",
            Priority.HIGH,
            List.of("production"),
            LocalDate.now().minusDays(3),
            true, admin.getId()),
        createTask("Code review",
            "3 PR en attente",
            Priority.MEDIUM,
            List.of("technique"),
            LocalDate.now().plusDays(1),
            true, admin.getId())
    );

    // 5 tâches pour alice
    List<Task> aliceTasks = List.of(
        createTask("Documentation API",
            "Mettre à jour les endpoints",
            Priority.MEDIUM,
            List.of("docs", "technique"),
            LocalDate.now().plusDays(14),
            false, alice.getId()),
        createTask("Tests unitaires",
            "Couverture > 80%",
            Priority.HIGH,
            List.of("tests", "qualité"),
            LocalDate.now().plusDays(5),
            false, alice.getId()),
        createTask("Team building",
            "Réserver le restaurant",
            Priority.LOW,
            List.of("équipe"),
            LocalDate.now().plusDays(30),
            false, alice.getId()),
        createTask("Formation Spring",
            "Module avancé",
            Priority.MEDIUM,
            List.of("formation"),
            LocalDate.now().plusDays(10),
            true, alice.getId()),
        createTask("Fournitures bureau",
            "Post-it et marqueurs",
            Priority.LOW,
            List.of("admin"),
            LocalDate.now().plusDays(20),
            false, alice.getId())
    );

    taskRepository.saveAll(adminTasks);
    taskRepository.saveAll(aliceTasks);
    System.out.println("Données de démonstration "
        + "créées pour 2 utilisateurs.");
}
```

Le handler `DuplicateKeyException` est identique à celui de
l'exercice 8.

## Conclusion de la partie

Dans cette partie, vous avez appris à préparer votre application pour
un usage réel. Le `DataInitializer` avec `CommandLineRunner` permet de
pré-remplir la base de données au premier démarrage, ce qui est
indispensable en développement et utile pour les démonstrations. Le
seeding conditionnel garantit qu'on ne duplique jamais les données. Et
la gestion de `DuplicateKeyException` transforme une erreur technique
incompréhensible en une réponse HTTP 409 claire et exploitable par le
client. Votre application est maintenant véritablement
« production-ready ».
