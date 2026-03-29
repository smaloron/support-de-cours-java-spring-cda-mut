# Module 7 : Tester Votre Application Spring Boot

Félicitations, votre application est maintenant complète et fonctionnelle ! Mais comment pouvez-vous être sûr qu'elle le restera ? Imaginez un constructeur automobile qui assemble une voiture mais ne la teste jamais. Il ne vérifie ni les freins, ni le moteur, ni la direction. Confieriez-vous votre sécurité à cette voiture ? Certainement pas.

En développement logiciel, c'est la même chose. Le code que nous écrivons est notre véhicule. Les tests sont notre circuit d'essai, nos crash-tests, nos contrôles qualité. Ils sont le filet de sécurité qui nous permet de modifier notre code, d'ajouter des fonctionnalités et de corriger des bugs avec **confiance**, en sachant que nous n'avons rien cassé d'existant.

Ce module est peut-être le plus important pour votre future carrière de développeur professionnel. Nous allons apprendre à construire ce filet de sécurité. Nous verrons comment tester chaque pièce de notre application de manière isolée (tests unitaires), puis comment tester la collaboration de toutes ces pièces ensemble (tests d'intégration). Maîtriser les tests, c'est passer du statut d'artisan à celui d'ingénieur.

## Objectifs Pédagogiques

À l'issue de ce module, vous serez capable de :

*   **Différencier** un test unitaire d'un test d'intégration et savoir quand utiliser chacun.
*   **Comprendre en profondeur** la notion de Mock : pourquoi, quand et comment simuler des dépendances.
*   **Écrire** des tests unitaires pour la logique métier (services) en utilisant JUnit 5 et Mockito.
*   **Écrire** des tests d'intégration pour les contrôleurs REST et la couche de persistance.
*   **Connaître et utiliser** les différents types de tests proposés par Spring Boot (`@SpringBootTest`, `@WebMvcTest`, `@DataMongoTest`, `@JsonTest`).
*   **Utiliser** les outils et annotations de l'écosystème Spring Boot Test.
*   **Appliquer** les bonnes pratiques de test comme le pattern Arrange-Act-Assert (AAA) et les principes FAST.
*   **Mettre en place** des tests avec une base de données réelle via TestContainers.

## Notions Abordées et Compétences REAC

Ce module couvre les compétences qui garantissent la qualité et la maintenabilité du logiciel.

*   **Principes de test :** FAST, Arrange-Act-Assert.
*   **La notion de Mock en détail :** Mock, Stub, Spy — différences et cas d'usage.
*   **Tests Unitaires :** JUnit 5, Mockito (`@Mock`, `@InjectMocks`, `@Spy`).
*   **Tests d'Intégration :** Spring Boot Test, `MockMvc`, TestContainers.
*   **Tests en "tranches" (Slices) :** `@WebMvcTest`, `@DataMongoTest`, `@JsonTest`.
*   **Test complet :** `@SpringBootTest`.
*   **Couverture de code :** Rôle de Jacoco.

Ces notions sont au cœur de la validation des compétences du REAC :

*   **CCP 3 - Concevoir et développer une application multicouche répartie :** La production de tests automatisés est une activité implicite mais fondamentale de cette compétence. Elle garantit la non-régression et la qualité du code livré, des critères essentiels pour valider la compétence de développement.

---

## 1. Les Principes Fondamentaux du Test

Avant de coder, posons deux règles d'or.

### Les Principes FAST

Un bon test unitaire doit être **FAST** :
*   **F**ast (Rapide) : Il doit s'exécuter en quelques millisecondes. Une suite de milliers de tests doit tourner en quelques secondes.
*   **I**solated (Isolé) : Il ne doit dépendre d'aucun autre test, ni d'un environnement externe (réseau, base de données...).
*   **R**epeatable (Répétable) : Il doit donner le même résultat à chaque exécution, peu importe le contexte.
*   **S**elf-Validating (Auto-validant) : Le test doit pouvoir déterminer lui-même s'il a réussi ou échoué, sans intervention manuelle.
*   **T**imely (Opportun) : Les tests doivent être écrits en temps opportun, idéalement juste avant ou en même temps que le code qu'ils valident.

### Le Pattern Arrange-Act-Assert (AAA)

C'est la structure universelle d'un test propre et lisible.

**Analogie :** C'est une recette de cuisine pour un test.
1.  **Arrange (Préparer) :** On met en place tous les ingrédients et les conditions initiales. On prépare les objets, on configure les mocks...
2.  **Act (Agir) :** On exécute l'action que l'on veut tester. C'est l'appel à la méthode cible.
3.  **Assert (Vérifier) :** On vérifie que le résultat obtenu est bien celui qu'on attendait. C'est la dégustation du plat.

Respecter cette structure rend vos tests incroyablement faciles à comprendre.

### Cycle de Vie des Tests : `@BeforeEach` et `@AfterEach`

Souvent, plusieurs tests dans une même classe ont besoin des mêmes données de départ. Au lieu de répéter ce code dans chaque méthode de test, on utilise les annotations de cycle de vie de JUnit 5.

**Analogie :** Avant chaque plat d'un repas (chaque `@Test`), le serveur met des couverts propres (`@BeforeEach`). Après chaque plat, il débarrasse la table (`@AfterEach`).

```java
@ExtendWith(MockitoExtension.class)
class TaskServiceTest {

    @Mock
    private TaskRepository taskRepository;

    @InjectMocks
    private TaskService taskService;

    private Task task;
    private TaskDTO taskDTO;

    @BeforeEach // Cette méthode est exécutée AVANT chaque @Test
    void setUp() {
        System.out.println("Préparation des données de test...");
        // Arrange commun à plusieurs tests
        task = new Task();
        task.setId("task-1");
        task.setTitle("Tâche de test");

        taskDTO = new TaskDTO();
        taskDTO.setId("task-1");
        taskDTO.setTitle("Tâche de test");
    }

    @Test
    void shouldFindTaskById() {
        // Arrange
        when(taskRepository.findById("task-1")).thenReturn(Optional.of(task));

        // Act
        TaskDTO result = taskService.findTaskById("task-1");

        // Assert
        assertEquals(taskDTO.getTitle(), result.getTitle());
    }

    @Test
    void anotherTestUsingTheSameSetup() {
        // Le `task` et `taskDTO` sont déjà initialisés grâce à setUp()
        // ...
    }
}
```
*   `@BeforeAll` / `@AfterAll` : Exécuté une seule fois pour toute la classe de test (doit être `static`).


---

## 2. La Notion de Mock en Profondeur

Avant de plonger dans le code des tests, il est essentiel de comprendre en profondeur l'un des concepts les plus importants du test logiciel : le **Mock** (ou "doublure de test").

### 2.1 Pourquoi a-t-on besoin de Mocks ?

**Analogie du crash-test automobile :** Quand les ingénieurs testent les airbags d'une voiture, ils n'utilisent pas de vrais passagers. Ils utilisent des **mannequins** — des simulacres qui reproduisent le comportement d'un humain (poids, posture, articulations) sans être de vrais humains. En développement, un Mock est ce mannequin.

Dans une application Spring Boot, les classes ont des **dépendances**. Par exemple :
- `TaskService` dépend de `TaskRepository`
- `TaskController` dépend de `TaskService`
- `TaskRepository` dépend d'une base de données MongoDB

Si, pour tester `TaskService`, on doit démarrer une vraie base de données MongoDB, alors :
- Le test devient **lent** (violation du principe Fast)
- Le test n'est plus **isolé** (il dépend de la base de données)
- Le test n'est plus **répétable** (les données peuvent changer)

**La solution : remplacer les dépendances réelles par des simulations contrôlées — des Mocks.**

### 2.2 Les Trois Types de Doublures de Test

Mockito, la bibliothèque de simulation utilisée avec Spring, propose trois types de doublures. Il est crucial de comprendre leurs différences.

#### a) Le Mock : le simulacre total

Un **Mock** est un objet "vide" qui ne fait rien par défaut. Toutes ses méthodes retournent `null`, `0`, `false` ou une collection vide. C'est à **vous** de lui dire quoi faire grâce à `when(...).thenReturn(...)`.

**Analogie :** C'est un acteur qui ne connaît pas son texte. Vous devez lui souffler chaque réplique avant qu'il la prononce.

```java
@Mock
private TaskRepository taskRepository;

// Par défaut, taskRepository.findById("123") retourne null.
// On lui programme un comportement :
when(taskRepository.findById("123")).thenReturn(Optional.of(uneTask));
// Maintenant, quand on l'appelle avec "123", il retourne la task.
```

#### b) Le Stub : la réponse préfabriquée

Un **Stub** est techniquement similaire à un Mock, mais le terme met l'accent sur l'idée qu'on fournit des **réponses prédéfinies**. En Mockito, on crée un stub en utilisant `when(...).thenReturn(...)` sur un Mock. C'est la technique la plus courante.

```java
// Ceci est du "stubbing" : on programme une réponse fixe
when(taskRepository.findAll()).thenReturn(List.of(task1, task2, task3));
```

#### c) Le Spy : l'espion sur un objet réel

Un **Spy** enveloppe un **objet réel**. Par défaut, toutes les méthodes appellent la vraie implémentation. Mais on peut **surcharger** certaines méthodes si nécessaire. Le Spy est utile quand on veut garder le comportement réel d'un objet tout en contrôlant une ou deux méthodes.

**Analogie :** C'est un vrai cuisinier qui prépare ses plats normalement, mais à qui vous demandez de remplacer un seul ingrédient dans sa recette.

```java
@Spy
private TaskService taskService = new TaskService(taskRepository);

// Toutes les méthodes de taskService fonctionnent normalement,
// SAUF celle-ci qu'on surcharge :
doReturn(taskDTO).when(taskService).findTaskById("123");
```

> **Attention :** Pour les Spy, on utilise `doReturn(...).when(...)` au lieu de `when(...).thenReturn(...)`. C'est une différence syntaxique importante car avec `when(...).thenReturn(...)`, la vraie méthode serait d'abord exécutée avant d'être interceptée.

### 2.3 Tableau Récapitulatif

| Doublure | Comportement par défaut | Cas d'usage | Annotation Mockito |
|----------|------------------------|-------------|-------------------|
| **Mock** | Ne fait rien (retourne null/0/false) | Simuler entièrement une dépendance | `@Mock` |
| **Stub** | Réponses préprogrammées via `when().thenReturn()` | Fournir des données de test | `@Mock` + `when()` |
| **Spy** | Appelle la vraie implémentation | Tester un objet réel en contrôlant certaines méthodes | `@Spy` |

### 2.4 Les Annotations Mockito Essentielles

#### `@Mock` — Créer un simulacre

```java
@Mock
private TaskRepository taskRepository;
```
Crée un objet factice de `TaskRepository`. Aucune méthode ne fait quoi que ce soit tant qu'on ne la programme pas.

#### `@InjectMocks` — Injecter les mocks dans l'objet testé

```java
@InjectMocks
private TaskService taskService;
```
Crée une **vraie instance** de `TaskService` et y injecte automatiquement tous les `@Mock` déclarés dans la classe de test. C'est l'équivalent de ce que fait Spring avec `@Autowired`, mais sans démarrer le contexte Spring.

#### `@MockBean` — Le Mock de Spring Boot (pour les tests d'intégration)

```java
@MockBean
private TaskService taskService;
```
Crée un mock ET l'enregistre dans le **contexte Spring** du test. Utile uniquement dans les tests qui démarrent Spring (`@WebMvcTest`, `@SpringBootTest`...). C'est la version "Spring-aware" de `@Mock`.

#### `@Spy` — Espionner un objet réel

```java
@Spy
private List<String> realList = new ArrayList<>();
```
Enveloppe un objet réel. Les méthodes non surchargées fonctionnent normalement.

### 2.5 Les Méthodes de Programmation de Comportement

#### `when().thenReturn()` — Programmer une réponse

```java
// Quand findById est appelé avec "123", retourner un Optional contenant task
when(taskRepository.findById("123")).thenReturn(Optional.of(task));

// Quand save est appelé avec N'IMPORTE QUEL objet Task, retourner savedTask
when(taskRepository.save(any(Task.class))).thenReturn(savedTask);
```

#### `when().thenThrow()` — Programmer une exception

```java
// Quand findById est appelé avec "bad-id", lever une exception
when(taskRepository.findById("bad-id"))
    .thenThrow(new RuntimeException("Erreur de connexion"));
```

#### `when().thenAnswer()` — Programmer un comportement dynamique

Parfois, on veut que le mock retourne une valeur qui dépend de ce qu'on lui passe en argument :

```java
// La méthode save retourne l'objet qu'on lui a passé (simule l'ajout d'un ID)
when(taskRepository.save(any(Task.class))).thenAnswer(invocation -> {
    Task taskArgument = invocation.getArgument(0);
    taskArgument.setId("generated-id-" + UUID.randomUUID());
    return taskArgument;
});
```

### 2.6 La Vérification des Interactions avec `verify()`

Au-delà de vérifier le **résultat** d'une méthode, on veut parfois vérifier **comment** les dépendances ont été appelées. C'est le rôle de `verify()`.

```java
// Vérifier que save a été appelée exactement 1 fois
verify(taskRepository, times(1)).save(any(Task.class));

// Vérifier que delete n'a JAMAIS été appelée
verify(taskRepository, never()).deleteById(anyString());

// Vérifier que findAll a été appelée au moins 1 fois
verify(taskRepository, atLeastOnce()).findAll();

// Vérifier qu'aucune autre interaction n'a eu lieu sur le mock
verifyNoMoreInteractions(taskRepository);
```

### 2.7 Les Argument Matchers — Matcher Finement les Arguments

Quand on programme un mock avec `when()`, on peut être plus ou moins précis sur les arguments attendus :

```java
// Matcher exact : ne matche que l'argument "123"
when(taskRepository.findById("123")).thenReturn(Optional.of(task));

// Matcher générique : matche N'IMPORTE QUEL String
when(taskRepository.findById(anyString())).thenReturn(Optional.of(task));

// Matcher par type : matche N'IMPORTE QUEL objet Task
when(taskRepository.save(any(Task.class))).thenReturn(savedTask);

// Matcher avec condition : matche tout String qui commence par "task-"
when(taskRepository.findById(argThat(id -> id.startsWith("task-"))))
    .thenReturn(Optional.of(task));
```

> **Règle importante :** Si un argument utilise un matcher (`any()`, `anyString()`...), alors **tous** les arguments de l'appel doivent utiliser des matchers. On ne peut pas mélanger valeurs exactes et matchers.

```java
// ❌ INTERDIT : mélange valeur exacte + matcher
when(discountRepository.findByCodeAndIsActive("SUMMER10", anyBoolean()));

// ✅ CORRECT : tous les arguments utilisent des matchers
when(discountRepository.findByCodeAndIsActive(eq("SUMMER10"), anyBoolean()));
```

### 2.8 Argument Captor — Capturer les Arguments pour les Inspecter

Parfois, on veut capturer l'argument exact qui a été passé à un mock pour l'inspecter en détail :

```java
@Captor
private ArgumentCaptor<Task> taskCaptor;

@Test
void shouldSaveTaskWithCorrectFields() {
    // Arrange
    CreateTaskDTO dto = new CreateTaskDTO();
    dto.setTitle("Mon titre");
    dto.setDescription("Ma description");
    when(taskRepository.save(any(Task.class))).thenReturn(new Task());

    // Act
    taskService.createTask(dto);

    // Assert : on capture l'argument passé à save()
    verify(taskRepository).save(taskCaptor.capture());
    Task capturedTask = taskCaptor.getValue();

    assertEquals("Mon titre", capturedTask.getTitle());
    assertEquals("Ma description", capturedTask.getDescription());
    assertFalse(capturedTask.isCompleted()); // Doit être false par défaut
}
```

C'est très puissant : au lieu de vérifier seulement le résultat retourné par le service, on vérifie **exactement quel objet** le service a tenté de sauvegarder dans le repository.

---

### Exercice Pratique : Maîtriser les Mocks

#### Contexte

Vous travaillez sur un système de notification. Le `NotificationService` envoie des emails via un `EmailSender` et enregistre un log via un `NotificationLogRepository`. Votre mission est de tester le service en simulant toutes ses dépendances.

#### Classes Fournies

```java
// L'interface d'envoi d'email
public interface EmailSender {
    boolean send(String to, String subject, String body);
}

// Le repository de logs
public interface NotificationLogRepository {
    NotificationLog save(NotificationLog log);
}

// Le modèle de log
@Data
@NoArgsConstructor
@AllArgsConstructor
public class NotificationLog {
    private String id;
    private String recipient;
    private String subject;
    private boolean sentSuccessfully;
    private LocalDateTime sentAt;
}

// Le service à tester
@Service
@RequiredArgsConstructor
public class NotificationService {

    private final EmailSender emailSender;
    private final NotificationLogRepository logRepository;

    public NotificationLog sendNotification(String to, String subject, String body) {
        if (to == null || to.isBlank()) {
            throw new IllegalArgumentException("Le destinataire ne peut pas être vide.");
        }

        boolean success = emailSender.send(to, subject, body);

        NotificationLog log = new NotificationLog();
        log.setRecipient(to);
        log.setSubject(subject);
        log.setSentSuccessfully(success);
        log.setSentAt(LocalDateTime.now());

        return logRepository.save(log);
    }
}
```

#### Consignes

Écrivez la classe `NotificationServiceTest` avec les tests suivants :

1. **Test de succès :** L'email est envoyé avec succès. Vérifiez que le log enregistré a `sentSuccessfully = true`.
2. **Test d'échec d'envoi :** `EmailSender.send()` retourne `false`. Vérifiez que le log a `sentSuccessfully = false` et que le log a quand même été sauvegardé.
3. **Test de validation :** Si le destinataire est vide, une `IllegalArgumentException` doit être levée. Vérifiez que ni `emailSender.send()` ni `logRepository.save()` n'ont été appelés.
4. **Test avec ArgumentCaptor :** Capturez le `NotificationLog` passé à `logRepository.save()` et vérifiez que son `recipient` et son `subject` sont corrects.

---

#### Correction de l'Exercice Mock {collapsible='true'}

```java
package com.example.notification.service;

import com.example.notification.model.NotificationLog;
import com.example.notification.repository.NotificationLogRepository;
import com.example.notification.sender.EmailSender;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.Captor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Tests unitaires pour NotificationService")
class NotificationServiceTest {

    @Mock
    private EmailSender emailSender;

    @Mock
    private NotificationLogRepository logRepository;

    @InjectMocks
    private NotificationService notificationService;

    @Captor
    private ArgumentCaptor<NotificationLog> logCaptor;

    // -------------------------------------------------------
    // Test 1 : Envoi réussi
    // -------------------------------------------------------
    @Test
    @DisplayName("Doit enregistrer un log avec succès quand l'email est envoyé")
    void shouldLogSuccess_whenEmailSentSuccessfully() {
        // ARRANGE
        when(emailSender.send("alice@test.com", "Bienvenue", "Contenu"))
            .thenReturn(true);
        when(logRepository.save(any(NotificationLog.class)))
            .thenAnswer(invocation -> {
                NotificationLog arg = invocation.getArgument(0);
                arg.setId("log-1");
                return arg;
            });

        // ACT
        NotificationLog result = notificationService
            .sendNotification("alice@test.com", "Bienvenue", "Contenu");

        // ASSERT
        assertNotNull(result);
        assertTrue(result.isSentSuccessfully());
        assertEquals("alice@test.com", result.getRecipient());
        verify(emailSender, times(1)).send("alice@test.com", "Bienvenue", "Contenu");
        verify(logRepository, times(1)).save(any(NotificationLog.class));
    }

    // -------------------------------------------------------
    // Test 2 : Échec d'envoi
    // -------------------------------------------------------
    @Test
    @DisplayName("Doit enregistrer un log en échec quand l'envoi échoue")
    void shouldLogFailure_whenEmailSendingFails() {
        // ARRANGE
        when(emailSender.send(anyString(), anyString(), anyString()))
            .thenReturn(false);
        when(logRepository.save(any(NotificationLog.class)))
            .thenAnswer(invocation -> invocation.getArgument(0));

        // ACT
        NotificationLog result = notificationService
            .sendNotification("bob@test.com", "Alerte", "Contenu");

        // ASSERT
        assertNotNull(result);
        assertFalse(result.isSentSuccessfully());
        // Le log doit quand même avoir été sauvegardé
        verify(logRepository, times(1)).save(any(NotificationLog.class));
    }

    // -------------------------------------------------------
    // Test 3 : Validation du destinataire
    // -------------------------------------------------------
    @Test
    @DisplayName("Doit lever IllegalArgumentException si le destinataire est vide")
    void shouldThrowException_whenRecipientIsBlank() {
        // ACT & ASSERT
        assertThrows(IllegalArgumentException.class, () ->
            notificationService.sendNotification("", "Sujet", "Corps")
        );

        // Vérifier que ni l'emailSender ni le repository n'ont été appelés
        verify(emailSender, never()).send(anyString(), anyString(), anyString());
        verify(logRepository, never()).save(any(NotificationLog.class));
    }

    // -------------------------------------------------------
    // Test 4 : Capture d'arguments
    // -------------------------------------------------------
    @Test
    @DisplayName("Doit sauvegarder un log avec les bons champs (captor)")
    void shouldCaptureLogWithCorrectFields() {
        // ARRANGE
        when(emailSender.send(anyString(), anyString(), anyString()))
            .thenReturn(true);
        when(logRepository.save(any(NotificationLog.class)))
            .thenAnswer(invocation -> invocation.getArgument(0));

        // ACT
        notificationService.sendNotification("charlie@test.com", "Rappel", "Contenu");

        // ASSERT : capturer l'argument passé à save()
        verify(logRepository).save(logCaptor.capture());
        NotificationLog captured = logCaptor.getValue();

        assertEquals("charlie@test.com", captured.getRecipient());
        assertEquals("Rappel", captured.getSubject());
        assertTrue(captured.isSentSuccessfully());
        assertNotNull(captured.getSentAt());
    }
}
```

---

## 3. Le Test Unitaire : Isoler la Logique Métier

Un test unitaire se concentre sur une seule et unique chose : une méthode, une classe. Il teste la logique en isolation totale.

**Analogie :** Pour tester la recette d'une sauce, vous n'avez pas besoin de préparer le plat principal, ni de mettre la table. Vous goûtez uniquement la sauce.

Pour tester notre `TaskService`, nous ne voulons pas dépendre d'un vrai `TaskRepository` qui parlerait à une base de données. Ce serait lent et non isolé. Nous allons donc utiliser **Mockito** pour créer un **mock**, un "simulacre" de `TaskRepository`.

<procedure title="Écrire un test unitaire pour TaskService">
    <step>
        <b>Préparer la classe de test</b>
        <p>
        Dans <code>src/test/java</code>, créez une classe <code>TaskServiceTest</code>. Nous utilisons des annotations de Mockito pour injecter notre service et ses mocks.
        </p>

```java
        @ExtendWith(MockitoExtension.class) // Active Mockito
        class TaskServiceTest {
        
            @Mock // Crée un mock (un faux) TaskRepository
            private TaskRepository taskRepository;
        
            @InjectMocks // Crée une instance de TaskService et y injecte les mocks
            private TaskService taskService;
        }
```

</step>
    <step>
        <b>Écrire un test pour la création de tâche (cas de succès)</b>
        <p>
        Nous allons tester la méthode <code>createTask</code>.
        </p>

```java
        @Test
        void shouldCreateTaskSuccessfully() {
            // 1. Arrange (Préparer)
            CreateTaskDTO dto = new CreateTaskDTO();
            dto.setTitle("Test Title");
            dto.setDescription("Test Description");
            
            Task taskToSave = new Task();
            taskToSave.setTitle(dto.getTitle());
            taskToSave.setDescription(dto.getDescription());
            taskToSave.setCompleted(false);

            Task savedTask = new Task();
            savedTask.setId("123");
            savedTask.setTitle("Test Title");
            savedTask.setDescription("Test Description");
            savedTask.setCompleted(false);

            // On dit au mock : "Quand on appelle ta méthode save avec N'IMPORTE QUEL Task,
            // alors retourne l'objet savedTask"
            when(taskRepository.save(any(Task.class))).thenReturn(savedTask);
            
            // 2. Act (Agir)
            TaskDTO result = taskService.createTask(dto);

            // 3. Assert (Vérifier)
            assertNotNull(result);
            assertEquals("123", result.getId());
            assertEquals("Test Title", result.getTitle());

            // On peut aussi vérifier que la méthode du mock a bien été appelée
            verify(taskRepository, times(1)).save(any(Task.class));
        }
```

</step>
</procedure>

Nous avons testé la logique de `TaskService` (conversion du DTO, appel au repository) sans jamais toucher à une base de données. C'est rapide, isolé et répétable.

---


### Les Assertions Fondamentales de JUnit 5 (Jupiter)

JUnit 5 fournit une classe `org.junit.jupiter.api.Assertions` qui contient toutes les méthodes statiques dont nous avons besoin. Il suffit de les importer statiquement pour une meilleure lisibilité.

#### Les assertions classiques

```java
import static org.junit.jupiter.api.Assertions.*;
```

##### `assertEquals` et `assertNotEquals` : L'Égalité

C'est l'assertion la plus utilisée. Elle vérifie que la valeur obtenue est égale à la valeur attendue.

| Méthode                 | Description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| `assertEquals(expected, actual)` | Vérifie que `expected` et `actual` sont égaux (`.equals()`). |
| `assertNotEquals(unexpected, actual)` | Vérifie que `unexpected` et `actual` ne sont pas égaux.  |

**Exemple concret : Tester un DTO Mapping**
```java
@Test
void shouldMapEntityToDTO() {
    // Arrange
    Task entity = new Task();
    entity.setId("123");
    entity.setTitle("Titre de la tâche");

    // Act
    TaskDTO dto = taskMapper.toDto(entity);

    // Assert
    assertEquals("123", dto.getId());
    assertEquals("Titre de la tâche", dto.getTitle(), "Le titre du DTO est incorrect.");
}
```
> **Bonne pratique :** La signature est toujours `(attendu, obtenu)`. Vous pouvez ajouter un message en dernier argument qui s'affichera si le test échoue, ce qui est très utile pour le débogage.

##### `assertTrue` et `assertFalse` : Les Conditions Booléennes

Idéal pour vérifier l'état d'un objet ou le résultat d'une méthode retournant un booléen.

| Méthode           | Description                               |
| ----------------- | ----------------------------------------- |
| `assertTrue(condition)` | Vérifie que la condition est `true`.    |
| `assertFalse(condition)` | Vérifie que la condition est `false`. |

**Exemple concret : Vérifier l'état d'une tâche**
```java
@Test
void shouldBeCompletedAfterUpdate() {
    // Arrange
    Task task = new Task();
    task.setCompleted(false);

    // Act
    task.setCompleted(true);

    // Assert
    assertTrue(task.isCompleted(), "La tâche devrait être marquée comme terminée.");
}
```

##### `assertNull` et `assertNotNull` : La Nullité

Essentiel pour vérifier qu'un objet a été créé ou, au contraire, qu'il est bien nul dans un cas d'erreur.

| Méthode           | Description                                   |
| ----------------- | --------------------------------------------- |
| `assertNull(object)` | Vérifie que l'objet est `null`.             |
| `assertNotNull(object)` | Vérifie que l'objet n'est pas `null`.   |

**Exemple concret : Création d'un objet**
```java
@Test
void shouldReturnAValidObjectOnCreation() {
    // Act
    TaskDTO createdTask = taskService.createTask(new CreateTaskDTO());

    // Assert
    assertNotNull(createdTask, "L'objet créé ne doit pas être nul.");
    assertNotNull(createdTask.getId(), "L'ID généré ne doit pas être nul.");
}
```

##### `assertThrows` : La Gestion des Exceptions

Comment tester qu'une méthode lève bien une exception quand elle le doit ? C'est le rôle de `assertThrows`. C'est une assertion cruciale pour tester les cas d'erreur et la robustesse de votre code.

| Méthode                                | Description                                                  |
| -------------------------------------- | ------------------------------------------------------------ |
| `assertThrows(expectedType, executable)` | Vérifie que l'exécution du code `executable` lève une exception du type `expectedType`. |

**Exemple concret : Tester une validation de service**
```java
@Test
void shouldThrowExceptionWhenTaskNotFound() {
    // Arrange
    when(taskRepository.findById("invalid-id")).thenReturn(Optional.empty());

    // Act & Assert
    // On vérifie que l'appel de la lambda lève bien l'exception attendue.
    ResourceNotFoundException exception = assertThrows(
        ResourceNotFoundException.class, 
        () -> {
            taskService.findTaskById("invalid-id");
        }
    );

    // On peut même faire une assertion sur le message de l'exception !
    assertEquals("Tâche non trouvée avec l'ID : invalid-id", exception.getMessage());
}
```

##### `assertAll` : Regrouper les Assertions

Parfois, vous voulez vérifier plusieurs propriétés d'un même objet. Si la première assertion échoue, les suivantes ne seront pas exécutées, et vous n'aurez qu'une information partielle. `assertAll` exécute toutes les assertions fournies et rapporte tous les échecs.

**Exemple concret : Valider un objet complexe**
```java
@Test
void shouldCreateTaskWithCorrectProperties() {
    // Act
    TaskDTO result = taskService.createTask(/* ... */);
    
    // Assert
    assertAll("Propriétés de la tâche",
        () -> assertEquals("Titre attendu", result.getTitle()),
        () -> assertFalse(result.isCompleted(), "La tâche ne doit pas être terminée à la création."),
        () -> assertNotNull(result.getId(), "L'ID ne doit pas être nul.")
    );
}
```

---

#### Assertions sur les API REST avec Spring `MockMvc`

Quand on teste un contrôleur, on ne veut pas seulement tester la logique Java, mais aussi la **réponse HTTP** : le code de statut, les en-têtes, et surtout le corps de la réponse (souvent du JSON). L'objet `MockMvc` de Spring Test nous permet de faire cela de manière très élégante.

Les assertions se font avec la méthode `.andExpect()`, qui prend un `ResultMatcher`.

```java
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
import static org.hamcrest.Matchers.*; // Pour les matchers comme is()
```

##### `status()` : Vérifier le Code de Statut HTTP

C'est la première chose à vérifier. Le service a-t-il répondu `200 OK`, `201 Created`, `404 Not Found` ?

**Exemple :**
```java
mockMvc.perform(get("/api/tasks/123"))
    .andExpect(status().isOk()); // 200

mockMvc.perform(post("/api/tasks").content("{...}"))
    .andExpect(status().isCreated()); // 201

mockMvc.perform(get("/api/tasks/invalid-id"))
    .andExpect(status().isNotFound()); // 404
```

##### `header()` : Vérifier les En-têtes de la Réponse

Utile pour vérifier le `Content-Type` ou un en-tête `Location` après une création de ressource.

**Exemple :**
```java
mockMvc.perform(get("/api/tasks"))
    .andExpect(status().isOk())
    .andExpect(header().string("Content-Type", "application/json"));
```

##### `jsonPath()` : L'Assertion la plus Puissante pour les API

`jsonPath()` vous permet de naviguer dans le corps JSON de la réponse et de faire des assertions sur des valeurs spécifiques. Il utilise la syntaxe "JsonPath".
- `$` : La racine du document.
- `$.name` : La valeur du champ "name" à la racine.
- `$[0].name` : La valeur du champ "name" du premier élément d'un tableau.
- `$.length()` : La taille d'un tableau (avec Hamcrest).

**Exemple concret : Tester un `GET` sur une collection**
```java
@Test
void shouldReturnListOfTasks() throws Exception {
    // Arrange: le service est mocké et retourne une liste de deux tâches
    // ...

    // Act & Assert
    mockMvc.perform(get("/api/tasks"))
        .andExpect(status().isOk())
        .andExpect(header().string("Content-Type", "application/json"))
        // Vérifie que la réponse est un tableau JSON de 2 éléments
        .andExpect(jsonPath("$", hasSize(2)))
        // Vérifie la valeur du champ "title" du premier élément
        .andExpect(jsonPath("$[0].title", is("Première Tâche")))
        // Vérifie que le champ "completed" du second élément est false
        .andExpect(jsonPath("$[1].completed", is(false)));
}
```

---

#### Améliorer la Lisibilité avec AssertJ (Bonne Pratique)

Bien que JUnit 5 soit excellent, de nombreux développeurs préfèrent une bibliothèque d'assertions tierce comme **AssertJ**. Sa syntaxe "fluide" est souvent jugée plus proche du langage naturel.

Spring Boot inclut AssertJ par défaut dans son `spring-boot-starter-test`.

**Comparaison :**

**JUnit 5 :**
```java
assertEquals(4, cart.getItems().size());
assertTrue(cart.isPaid());
assertEquals("PENDING", cart.getStatus());
```

**AssertJ :**
```java
import static org.assertj.core.api.Assertions.*;

// ...

assertThat(cart.getItems()).hasSize(4);
assertThat(cart.isPaid()).isTrue();
assertThat(cart.getStatus()).isEqualTo("PENDING");
```

##### Pourquoi utiliser AssertJ ?

1.  **Lisibilité :** `assertThat(result).isEqualTo(expected)` est souvent plus facile à lire que `assertEquals(expected, result)`.
2.  **Découvrabilité :** Après `assertThat(...)`, votre IDE vous proposera une liste très riche d'assertions possibles (`.hasSize()`, `.contains()`, `.startsWith()`, `.isInstanceOf()`, etc.), ce qui est excellent pour l'apprentissage.
3.  **Messages d'erreur :** Les messages d'échec d'AssertJ sont souvent plus détaillés et plus clairs.

**Exemple concret avec AssertJ :**
```java
@Test
void shouldCreateTaskWithCorrectProperties_withAssertJ() {
    // Act
    TaskDTO result = taskService.createTask(/* ... */);
    
    // Assert
    assertThat(result).isNotNull();
    assertThat(result.getTitle()).isEqualTo("Titre attendu");
    assertThat(result.isCompleted())
        .withFailMessage("Une nouvelle tâche ne devrait pas être complétée")
        .isFalse();
    assertThat(result.getId()).isNotBlank();
}
```

#### Conclusion sur les assertions

Maîtriser les assertions est une compétence fondamentale qui transforme un simple script de test en un véritable outil de vérification de la qualité.

*   **Commencez avec JUnit 5 :** Ses assertions de base couvrent 90% de vos besoins en tests unitaires.
*   **Utilisez `MockMvc` et `jsonPath` :** C'est la méthode standard et la plus puissante pour valider vos API REST dans les tests d'intégration.
*   **Adoptez AssertJ :** Considérez-le comme une amélioration de la qualité de vie. Il rendra vos tests plus expressifs, plus lisibles et plus faciles à maintenir.

Un bon test est un test avec des assertions précises, claires et robustes. Prenez le temps de bien les choisir et de bien les écrire.

---

### Factorisation et Lisibilité : Pattern Builder et Méthodes Utilitaires

Quand la création de vos objets de test devient complexe, le "Arrange" peut devenir illisible. Deux techniques permettent de nettoyer cela :

**1. Méthodes utilitaires privées :**
```java
@Test
void shouldCreateTaskSuccessfully() {
    // Arrange
    CreateTaskDTO dto = createSampleCreateTaskDTO();
    Task savedTask = createSampleSavedTask();
    when(taskRepository.save(any(Task.class))).thenReturn(savedTask);

    // Act
    TaskDTO result = taskService.createTask(dto);

    // Assert
    assertEquals(savedTask.getId(), result.getId());
}

private CreateTaskDTO createSampleCreateTaskDTO() {
    CreateTaskDTO dto = new CreateTaskDTO();
    dto.setTitle("Test Title");
    return dto;
}
// ...
```

**2. Pattern Builder (plus avancé et très puissant) :**
Ajoutez l'annotation `@Builder` de Lombok sur vos DTOs et entités.
```java
// Sur la classe TaskDTO
@Data
@Builder
public class TaskDTO { ... }

// Dans le test
@Test
void shouldCreateTaskSuccessfully() {
    // Arrange
    CreateTaskDTO dto = CreateTaskDTO.builder().title("Test Title").build();
    Task savedTask = Task.builder().id("123").title("Test Title").build();
    // ...
}
```
Le Builder rend la création d'objets de test très concise et lisible.


---

### **Exercice de Test Unitaire : Logique de Prix d'un Panier E-commerce**

Cet exercice vous met dans la peau d'un développeur travaillant sur un site de vente en ligne. Vous devez tester une nouvelle fonctionnalité : l'application d'un code de réduction sur le total d'un panier.

#### **Contexte** {id="contexte_3"}

Le service marketing souhaite lancer des campagnes de promotion. Pour cela, le système doit pouvoir valider un code promo et appliquer la réduction correspondante. La logique est la suivante :
- Le code promo doit exister et être actif.
- Le montant total du panier doit être supérieur au montant minimum requis par le code promo.
- La réduction ne peut pas rendre le total du panier négatif.

Votre mission est d'écrire les tests unitaires pour le service qui gère cette logique, afin de garantir son bon fonctionnement avant le lancement de la campagne.

---

#### **Énoncé de l'Exercice**

1.  **Objectif :** Écrire une classe de test unitaire pour la méthode `applyDiscount(String cartId, String promoCode)` de la classe `PricingService` fournie ci-dessous.

2.  **Scénarios à tester :** Vous devez couvrir les scénarios suivants :
    *   **Cas Nominal (Succès) :** Le code promo est valide, le panier atteint le montant minimum. La réduction est appliquée correctement et le nouveau total est sauvegardé.
    *   **Cas d'Erreur (Code Invalide) :** Le code promo fourni n'existe pas ou n'est plus actif. La méthode doit lever une `DiscountCodeNotFoundException`.
    *   **Cas d'Erreur (Montant Minimum Non Atteint) :** Le code promo est valide, mais le total du panier est inférieur au montant minimum requis. La méthode doit lever une `InvalidCartException` avec un message clair.
    *   **Cas d'Erreur (Panier Inexistant) :** L'ID du panier fourni ne correspond à aucun panier existant. La méthode doit lever une `CartNotFoundException`.

3.  **Outils à utiliser :**
    *   **JUnit 5** pour la structure des tests.
    *   **Mockito** pour simuler le `CartRepository` et le `DiscountRepository`.

---

#### **Classes à Tester et Dépendances**

Voici le code nécessaire pour l'exercice. Vous devez écrire le test pour la classe `PricingService`.

#### **Service à Tester : `PricingService.java`**
```java
package com.example.ecommerce.service;

import com.example.ecommerce.exception.CartNotFoundException;
import com.example.ecommerce.exception.DiscountCodeNotFoundException;
import com.example.ecommerce.exception.InvalidCartException;
import com.example.ecommerce.model.Cart;
import com.example.ecommerce.model.Discount;
import com.example.ecommerce.repository.CartRepository;
import com.example.ecommerce.repository.DiscountRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;

@Service
@RequiredArgsConstructor
public class PricingService {

    private final CartRepository cartRepository;
    private final DiscountRepository discountRepository;

    public Cart applyDiscount(String cartId, String promoCode) {
        // 1. Récupérer le panier
        Cart cart = cartRepository.findById(cartId)
            .orElseThrow(() -> new CartNotFoundException("Panier non trouvé."));

        // 2. Récupérer et valider le code promo
        Discount discount = discountRepository.findByCodeAndIsActive(promoCode, true)
            .orElseThrow(() -> new DiscountCodeNotFoundException("Code promo invalide ou expiré."));

        // 3. Valider la règle métier : montant minimum
        if (cart.getTotalPrice().compareTo(discount.getMinimumPurchaseAmount()) < 0) {
            throw new InvalidCartException("Le montant du panier est insuffisant pour ce code promo.");
        }

        // 4. Appliquer la réduction
        BigDecimal newTotal = cart.getTotalPrice().subtract(discount.getDiscountAmount());
        cart.setTotalPrice(newTotal.max(BigDecimal.ZERO)); // Assure que le total ne devient pas négatif
        cart.setAppliedDiscountCode(promoCode);
        
        // 5. Sauvegarder le panier mis à jour
        return cartRepository.save(cart);
    }
}
```

#### **Dépendances (Modèles et Repositories)**
*Vous n'avez pas besoin d'implémenter ces interfaces, Mockito les simulera pour vous.*

```java
// Models
public class Cart {
    private String id;
    private BigDecimal totalPrice;
    private String appliedDiscountCode;
    // Getters & Setters...
}

public class Discount {
    private String code;
    private BigDecimal discountAmount;
    private BigDecimal minimumPurchaseAmount;
    private boolean isActive;
    // Getters & Setters...
}

// Repositories
public interface CartRepository {
    Optional<Cart> findById(String id);
    Cart save(Cart cart);
}

public interface DiscountRepository {
    Optional<Discount> findByCodeAndIsActive(String code, boolean isActive);
}
```

---

#### **Correction de l'Exercice** {collapsible='true'}

Voici une solution complète et bien structurée pour la classe de test `PricingServiceTest`.

##### **Structure de la classe de test**

Nous mettons en place la classe de test avec les mocks pour nos deux repositories et une méthode `setUp` pour initialiser les données communes, ce qui évite la répétition.

**`src/test/java/com/example/ecommerce/service/PricingServiceTest.java`**
```java
package com.example.ecommerce.service;

import com.example.ecommerce.exception.CartNotFoundException;
import com.example.ecommerce.exception.DiscountCodeNotFoundException;
import com.example.ecommerce.exception.InvalidCartException;
import com.example.ecommerce.model.Cart;
import com.example.ecommerce.model.Discount;
import com.example.ecommerce.repository.CartRepository;
import com.example.ecommerce.repository.DiscountRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Tests unitaires pour PricingService")
class PricingServiceTest {

    @Mock
    private CartRepository cartRepository;

    @Mock
    private DiscountRepository discountRepository;

    @InjectMocks
    private PricingService pricingService;

    private Cart testCart;
    private Discount testDiscount;

    @BeforeEach
    void setUp() {
        // Préparation d'un panier de test standard
        testCart = new Cart();
        testCart.setId("cart-123");
        testCart.setTotalPrice(new BigDecimal("150.00"));

        // Préparation d'un code promo standard
        testDiscount = new Discount();
        testDiscount.setCode("SUMMER10");
        testDiscount.setDiscountAmount(new BigDecimal("10.00"));
        testDiscount.setMinimumPurchaseAmount(new BigDecimal("100.00"));
        testDiscount.setActive(true);
    }
}
```

##### **Test du Scénario 1 : Cas Nominal (Succès)**
```java
    @Test
    @DisplayName("Doit appliquer la réduction si le panier et le code sont valides")
    void shouldApplyDiscount_whenCartAndCodeAreValid() {
        // --- ARRANGE ---
        when(cartRepository.findById("cart-123")).thenReturn(Optional.of(testCart));
        when(discountRepository.findByCodeAndIsActive("SUMMER10", true)).thenReturn(Optional.of(testDiscount));
        
        // Simuler le comportement de la méthode save
        when(cartRepository.save(any(Cart.class))).thenAnswer(invocation -> invocation.getArgument(0));

        // --- ACT ---
        Cart updatedCart = pricingService.applyDiscount("cart-123", "SUMMER10");

        // --- ASSERT ---
        assertNotNull(updatedCart);
        // 150.00 - 10.00 = 140.00
        assertEquals(0, new BigDecimal("140.00").compareTo(updatedCart.getTotalPrice()));
        assertEquals("SUMMER10", updatedCart.getAppliedDiscountCode());
        verify(cartRepository, times(1)).save(testCart);
    }
```

##### **Test du Scénario 2 : Erreur - Code Invalide**
```java
    @Test
    @DisplayName("Doit lever DiscountCodeNotFoundException si le code est invalide")
    void shouldThrowException_whenDiscountCodeIsInvalid() {
        // --- ARRANGE ---
        when(cartRepository.findById("cart-123")).thenReturn(Optional.of(testCart));
        // On configure le mock pour qu'il ne trouve PAS de code promo
        when(discountRepository.findByCodeAndIsActive("INVALIDCODE", true)).thenReturn(Optional.empty());

        // --- ACT & ASSERT ---
        assertThrows(
            DiscountCodeNotFoundException.class,
            () -> pricingService.applyDiscount("cart-123", "INVALIDCODE")
        );
        
        verify(cartRepository, never()).save(any());
    }
```

##### **Test du Scénario 3 : Erreur - Montant Minimum Non Atteint**
```java
    @Test
    @DisplayName("Doit lever InvalidCartException si le montant minimum n'est pas atteint")
    void shouldThrowException_whenMinimumAmountIsNotMet() {
        // --- ARRANGE ---
        // Le total du panier est de 150, on met le minimum requis à 200
        testDiscount.setMinimumPurchaseAmount(new BigDecimal("200.00"));
        
        when(cartRepository.findById("cart-123")).thenReturn(Optional.of(testCart));
        when(discountRepository.findByCodeAndIsActive("SUMMER10", true)).thenReturn(Optional.of(testDiscount));

        // --- ACT & ASSERT ---
        InvalidCartException exception = assertThrows(
            InvalidCartException.class,
            () -> pricingService.applyDiscount("cart-123", "SUMMER10")
        );
        
        assertEquals("Le montant du panier est insuffisant pour ce code promo.", exception.getMessage());
        verify(cartRepository, never()).save(any());
    }
```

##### **Test du Scénario 4 : Erreur - Panier Inexistant**
```java
    @Test
    @DisplayName("Doit lever CartNotFoundException si le panier n'existe pas")
    void shouldThrowException_whenCartNotFound() {
        // --- ARRANGE ---
        // Le repository ne trouve pas le panier
        when(cartRepository.findById(anyString())).thenReturn(Optional.empty());
        
        // --- ACT & ASSERT ---
        assertThrows(
            CartNotFoundException.class,
            () -> pricingService.applyDiscount("non-existent-cart", "SUMMER10")
        );
        
        // On s'assure qu'on n'a même pas essayé de chercher un code promo
        verify(discountRepository, never()).findByCodeAndIsActive(anyString(), anyBoolean());
        verify(cartRepository, never()).save(any());
    }
```

---

## 4. Les Différents Types de Tests Proposés par Spring Boot

Spring Boot propose une palette riche d'annotations de test. Chacune cible une **couche spécifique** de l'application. Comprendre quand utiliser chaque type est une compétence clé du développeur professionnel.

### 4.1 Vue d'Ensemble : La Pyramide des Tests Spring

```mermaid
graph TD
    A["@SpringBootTest<br/>Test Complet<br/><i>Test bout en bout (lent, complet)</i>"]
    A --> B["@WebMvcTest<br/>Contrôleurs"]
    A --> C["@JsonTest<br/>JSON"]
    A --> D["@DataMongoTest<br/>Persistance"]

    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style C fill:#bbf,stroke:#333
    style D fill:#bbf,stroke:#333

    B --> E["Tests Unitaires<br/>@ExtendWith(Mockito)<br/><i>Très rapide, isolé</i>"]
    C --> E
    D --> E

    style E fill:#bfb,stroke:#333
```

**Règle d'or :** Plus on monte dans la pyramide, plus les tests sont réalistes, mais lents. Plus on descend, plus ils sont rapides, mais isolés. Une bonne stratégie de test combine les trois niveaux.

### 4.2 `@SpringBootTest` — Le Test Complet (bout en bout)

#### Qu'est-ce que c'est ?

`@SpringBootTest` charge le **contexte complet** de l'application Spring Boot : tous les beans, toutes les configurations, toutes les couches. C'est le test le plus réaliste, mais aussi le plus lent.

**Analogie :** C'est un essai routier de la voiture entièrement montée, sur une vraie route. On teste tout le véhicule ensemble.

#### Quand l'utiliser ?

- Pour tester un flux complet de bout en bout (requête HTTP → Controller → Service → Repository → Base de données)
- Pour tester la configuration de sécurité
- Pour vérifier que tous les beans se connectent correctement au démarrage

#### Exemple Complet

```java
package com.example.doitnow;

import com.example.doitnow.dto.CreateTaskDTO;
import com.example.doitnow.dto.TaskDTO;
import com.example.doitnow.repository.TaskRepository;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.test.web.servlet.MockMvc;
import org.testcontainers.containers.MongoDBContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest                    // Charge TOUT le contexte Spring
@AutoConfigureMockMvc              // Configure MockMvc pour pouvoir simuler des requêtes HTTP
@Testcontainers                    // Active TestContainers pour la vraie base de données
@DisplayName("Tests bout en bout de l'API Tasks")
class TaskIntegrationTest {

    @Container
    static MongoDBContainer mongo = new MongoDBContainer("mongo:6.0");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.data.mongodb.uri", mongo::getReplicaSetUrl);
    }

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private TaskRepository taskRepository;

    @AfterEach
    void cleanUp() {
        taskRepository.deleteAll();
    }

    @Test
    @DisplayName("Flux complet : créer une tâche puis la retrouver")
    void shouldCreateAndRetrieveTask() throws Exception {
        // 1. Créer une tâche via POST
        CreateTaskDTO createDTO = new CreateTaskDTO();
        createDTO.setTitle("Tâche E2E");
        createDTO.setDescription("Test bout en bout");

        String responseJson = mockMvc.perform(post("/api/tasks")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(createDTO)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.title").value("Tâche E2E"))
            .andReturn()
            .getResponse()
            .getContentAsString();

        // 2. Extraire l'ID de la tâche créée
        TaskDTO created = objectMapper.readValue(responseJson, TaskDTO.class);
        String taskId = created.getId();

        // 3. Retrouver la tâche via GET
        mockMvc.perform(get("/api/tasks/{id}", taskId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.title").value("Tâche E2E"))
            .andExpect(jsonPath("$.description").value("Test bout en bout"))
            .andExpect(jsonPath("$.completed").value(false));
    }

    @Test
    @DisplayName("Doit retourner 404 pour une tâche inexistante")
    void shouldReturn404ForNonExistentTask() throws Exception {
        mockMvc.perform(get("/api/tasks/{id}", "id-qui-nexiste-pas"))
            .andExpect(status().isNotFound());
    }
}
```

> **Points clés :** Ici, RIEN n'est mocké. Le Controller appelle le vrai Service, qui appelle le vrai Repository, qui persiste dans une vraie base MongoDB (via TestContainers). C'est le test le plus réaliste possible.

### 4.3 `@WebMvcTest` — Le Test de la Couche Web (Contrôleurs)

#### Qu'est-ce que c'est ? {id="qu-est-ce-que-c-est_3"}

`@WebMvcTest` ne charge que les composants nécessaires à la couche web : les contrôleurs, les filtres, la sérialisation JSON, la validation `@Valid`, le `@ControllerAdvice`. Il **ne charge PAS** les services ni les repositories — ceux-ci doivent être mockés avec `@MockBean`.

**Analogie :** On teste uniquement le tableau de bord de la voiture. On vérifie que les boutons envoient les bonnes commandes, mais le moteur est simulé.

#### Quand l'utiliser ? {id="quand-l-utiliser_3"}

- Pour tester les endpoints REST (codes de statut, sérialisation JSON, validation)
- Pour tester la gestion des erreurs (le `@ControllerAdvice`)
- Pour tester les intercepteurs et filtres de sécurité

```java
@WebMvcTest(TaskController.class) // On cible uniquement TaskController
class TaskControllerTest {

    @Autowired
    private MockMvc mockMvc; // Utilitaire pour simuler des requêtes HTTP

    @MockBean // Crée un mock du service et le met dans le contexte Spring du test
    private TaskService taskService;
    
    @Test
    void shouldReturnListOfTasksWhenGetTasks() throws Exception {
        // Arrange
        TaskDTO task1 = new TaskDTO();
        task1.setId("1");
        task1.setTitle("Task 1");
        
        List<TaskDTO> tasks = Collections.singletonList(task1);

        when(taskService.getAllTasks()).thenReturn(tasks);
        
        // Act & Assert
        mockMvc.perform(get("/api/tasks"))
            .andExpect(status().isOk()) // Vérifie le code de statut HTTP
            .andExpect(jsonPath("$[0].title", is("Task 1"))); // Vérifie le contenu JSON
    }
}
```

### 4.4 `@DataMongoTest` — Le Test de la Couche de Persistance

#### Qu'est-ce que c'est ? {id="qu-est-ce-que-c-est_2"}

`@DataMongoTest` ne charge que les composants nécessaires à la persistance MongoDB : les repositories, la configuration MongoDB, les convertisseurs. Il **ne charge PAS** les contrôleurs ni les services.

**Analogie :** On teste uniquement le réservoir et le circuit d'essence. On vérifie que le carburant est bien stocké et distribué, sans démarrer le moteur.

#### Quand l'utiliser ? {id="quand-l-utiliser_2"}

- Pour tester les query methods de Spring Data
- Pour tester les requêtes `@Query` personnalisées
- Pour vérifier le mapping entité ↔ document MongoDB

```java
@DataMongoTest // Ne charge que la couche de persistance
@Testcontainers // Active la gestion des conteneurs par JUnit
class TaskRepositoryTest {
    
    @Container // Déclare un conteneur à gérer par le test
    static MongoDBContainer mongoDBContainer = new MongoDBContainer("mongo:latest");
    
    @DynamicPropertySource // Injecte dynamiquement l'URL de la BDD du conteneur
    static void setProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.data.mongodb.uri", mongoDBContainer::getReplicaSetUrl);
    }

    @Autowired
    private TaskRepository taskRepository;
    
    @Test
    void shouldSaveAndFindTask() {
        // Arrange
        Task task = new Task();
        task.setTitle("Integration Test");
        
        // Act
        Task savedTask = taskRepository.save(task);
        Optional<Task> foundTask = taskRepository.findById(savedTask.getId());
        
        // Assert
        assertTrue(foundTask.isPresent());
        assertEquals("Integration Test", foundTask.get().getTitle());
    }
}
```
Ce test est plus lent, mais il nous donne une confiance absolue dans le fait que notre mapping et nos requêtes fonctionnent avec une vraie base de données MongoDB.

### 4.5 `@JsonTest` — Le Test de Sérialisation/Désérialisation JSON

#### Qu'est-ce que c'est ? {id="qu-est-ce-que-c-est_1"}

`@JsonTest` est un test de tranche souvent méconnu mais très utile. Il charge uniquement la configuration de sérialisation JSON (Jackson). Il permet de vérifier que vos DTOs sont correctement sérialisés en JSON et désérialisés depuis du JSON.

**Analogie :** On teste que le traducteur de la voiture (le GPS vocal) traduit correctement les instructions. "Tournez à droite" ne doit pas devenir "Tournez à gauche".

#### Quand l'utiliser ? {id="quand-l-utiliser_1"}

- Pour tester les annotations Jackson (`@JsonProperty`, `@JsonIgnore`, `@JsonFormat`)
- Pour vérifier qu'un champ sensible n'apparaît pas dans le JSON
- Pour valider le format des dates, des nombres, etc.

#### Exemple Complet {id="exemple-complet_1"}

```java
package com.example.doitnow.dto;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.json.JsonTest;
import org.springframework.boot.test.json.JacksonTester;

import static org.assertj.core.api.Assertions.assertThat;

@JsonTest
@DisplayName("Tests de sérialisation JSON pour TaskDTO")
class TaskDTOJsonTest {

    @Autowired
    private JacksonTester<TaskDTO> jacksonTester;

    @Test
    @DisplayName("Doit sérialiser un TaskDTO en JSON correctement")
    void shouldSerializeTaskDTO() throws Exception {
        // Arrange
        TaskDTO dto = new TaskDTO();
        dto.setId("task-1");
        dto.setTitle("Apprendre Spring");
        dto.setCompleted(false);

        // Act & Assert
        assertThat(jacksonTester.write(dto))
            .hasJsonPathStringValue("$.id", "task-1")
            .hasJsonPathStringValue("$.title", "Apprendre Spring")
            .hasJsonPathBooleanValue("$.completed", false);
    }

    @Test
    @DisplayName("Doit désérialiser du JSON en TaskDTO correctement")
    void shouldDeserializeJsonToTaskDTO() throws Exception {
        // Arrange
        String json = """
            {
                "id": "task-1",
                "title": "Apprendre Spring",
                "completed": true
            }
            """;

        // Act & Assert
        assertThat(jacksonTester.parse(json))
            .hasFieldOrPropertyWithValue("id", "task-1")
            .hasFieldOrPropertyWithValue("title", "Apprendre Spring")
            .hasFieldOrPropertyWithValue("completed", true);
    }

    @Test
    @DisplayName("Ne doit PAS inclure un champ @JsonIgnore dans le JSON")
    void shouldIgnoreInternalField() throws Exception {
        // Arrange : supposons que TaskDTO a un champ @JsonIgnore "internalNote"
        TaskDTO dto = new TaskDTO();
        dto.setId("task-1");
        dto.setTitle("Test");

        // Act & Assert
        assertThat(jacksonTester.write(dto))
            .doesNotHaveJsonPath("$.internalNote");
    }
}
```

### 4.6 Tableau Comparatif des Types de Tests Spring Boot

| Annotation                                     | Portée              | Contexte Spring   | Vitesse       | Cas d'usage                  |
|------------------------------------------------|---------------------|-------------------|---------------|------------------------------|
| Aucune (`@ExtendWith(MockitoExtension.class)`) | Une classe          | Non               | ⚡ Très rapide | Logique métier (Services)    |
| `@JsonTest`                                    | Sérialisation JSON  | Partiel (Jackson) | ⚡ Très rapide | DTOs, format JSON            |
| `@WebMvcTest`                                  | Couche web          | Partiel (MVC)     | Rapide        | Contrôleurs REST, validation |
| `@DataMongoTest`                               | Persistance         | Partiel (Mongo)   | Moyen         | Repositories, query methods  |
| `@SpringBootTest`                              | Toute l'application | Complet           | Lent          | Flux bout en bout, config    |

### 4.7 `@Mock` vs `@MockitoBean` : Quand Utiliser Lequel ?

|                     | `@Mock` (Mockito)                     | `@MockitoBean` (Spring Boot 3.4+)     |
|---------------------|---------------------------------------|---------------------------------------|
| **Contexte Spring** | Non démarré                           | Démarré                               |
| **Utilisé avec**    | `@ExtendWith(MockitoExtension.class)` | `@WebMvcTest`, `@SpringBootTest`      |
| **Injection**       | Via `@InjectMocks`                    | Via le contexte Spring (`@Autowired`) |
| **Vitesse**         | Très rapide                           | Plus lent (contexte Spring)           |
| **Cas d'usage**     | Tests unitaires purs (Services)       | Tests d'intégration (Contrôleurs)     |

> **Note :** `@MockitoBean` remplace l'ancienne annotation `@MockBean` depuis Spring Boot 3.4. Le projet DoItNow utilise `@MockitoBean`.
---

### Exercice : Identifier le Bon Type de Test

Pour chaque scénario ci-dessous, indiquez quelle annotation de test vous utiliseriez et pourquoi.

1. Vous voulez vérifier que `TaskService.createTask()` lève une exception quand le titre est vide.
2. Vous voulez vérifier que `GET /api/tasks` retourne un code 200 et une liste JSON correcte.
3. Vous voulez vérifier que `TaskRepository.findByCompleted(true)` retourne bien uniquement les tâches terminées.
4. Vous voulez vérifier qu'un champ `password` annoté `@JsonIgnore` dans `UserDTO` n'apparaît jamais dans la réponse JSON.
5. Vous voulez vérifier le flux complet : créer une tâche via POST, puis la retrouver via GET et confirmer que les données sont cohérentes.

#### Correction {collapsible='true'}

1. **`@ExtendWith(MockitoExtension.class)`** — C'est un test unitaire pur du service. On mocke le repository et on teste la logique métier. Pas besoin de Spring.
2. **`@WebMvcTest(TaskController.class)`** — On teste la couche web uniquement. Le service sera mocké avec `@MockBean`.
3. **`@DataMongoTest` + `@Testcontainers`** — On teste la couche de persistance avec une vraie base de données MongoDB dans un conteneur Docker.
4. **`@JsonTest`** — On teste uniquement la sérialisation JSON. Le `JacksonTester` vérifie la présence ou l'absence de champs.
5. **`@SpringBootTest` + `@AutoConfigureMockMvc` + `@Testcontainers`** — On teste le flux complet de bout en bout. Tout le contexte Spring est chargé, avec une vraie base de données.

---

## 5. Le Test d'Intégration : Vérifier la Collaboration

Le test d'intégration vérifie que les différentes pièces de la maison fonctionnent bien ensemble. Il est plus lent, car il démarre souvent une partie ou la totalité de l'application Spring.

```plantuml
@startuml
title Portée des Tests

package "Application Complète" as AC {
    rectangle "Controller" as C
    rectangle "Service" as S
    rectangle "Repository" as R
    database "Database" as DB
}

C -u- S
S -u- R
R -u- DB

package "Test Unitaire (Service)" as SRV {
    rectangle "Service" as S_test
    component "Mock Repository" as M_repo
}
S_test -u- M_repo

package "Test de la Couche Web (@WebMvcTest)" as WEB {
    rectangle "Controller" as C_test
    component "Mock Service" as M_service
}
C_test -u- M_service

package "Test de Persistance (@DataMongoTest)" as MONGO {
    rectangle "Repository" as R_test
    database "Test DB" as DB_test
}
R_test -u- DB_test

SRV --[hidden]u- WEB
WEB --[hidden]u- MONGO
MONGO ----[hidden]u- AC

@enduml
```

### Exercice de Test d'Intégration : Validation de la Couche Controller

Cet exercice se concentre sur le test de la couche Présentation (`Controller`) d'une application. L'objectif est de s'assurer que les endpoints REST se comportent correctement en fonction des requêtes HTTP, sans avoir besoin de la logique métier réelle ou de la base de données.

#### **Contexte** {id="contexte_1"}

Nous allons travailler sur un `ProductController` pour une API e-commerce. Ce contrôleur expose des endpoints pour récupérer des produits et en créer de nouveaux. Votre mission est de créer une classe de test qui simule des appels HTTP à ces endpoints et vérifie que les réponses (codes de statut, contenu JSON) sont conformes aux attentes.

---

#### **Énoncé de l'Exercice** {id="nonc-de-l-exercice_1"}

1.  **Objectif :** Écrire une classe de test d'intégration pour `ProductController` en utilisant l'annotation `@WebMvcTest`.

2.  **Scénarios à tester :** Vous devez couvrir les trois scénarios suivants :
    *   **Récupération de tous les produits (Succès) :**
        *   Simuler une requête `GET` sur `/api/products`.
        *   Vérifier que le code de statut HTTP est `200 OK`.
        *   Vérifier que la réponse est un tableau JSON contenant les données attendues.
    *   **Création d'un produit (Erreur de Validation) :**
        *   Simuler une requête `POST` sur `/api/products` avec un corps JSON invalide (par exemple, un nom de produit vide ou un prix négatif).
        *   Vérifier que le code de statut HTTP est `400 Bad Request`.
        *   Vérifier que la logique du service (`productService.createProduct`) n'a **jamais** été appelée.
    *   **Récupération d'un produit inexistant (Erreur Métier) :**
        *   Simuler une requête `GET` sur `/api/products/{id}` avec un ID qui n'existe pas.
        *   Le `ProductService` (qui sera mocké) doit être configuré pour lever une `ProductNotFoundException`.
        *   Vérifier que le code de statut HTTP est `404 Not Found`.

3.  **Outils à utiliser :**
    *   **`@WebMvcTest`** pour ne charger que la couche web.
    *   **`MockMvc`** pour effectuer les requêtes HTTP simulées.
    *   **`@MockBean`** pour simuler le `ProductService`.
    *   Les **`ResultMatchers`** (`status()`, `jsonPath()`) pour les assertions.

---

#### **Classes à Tester et Dépendances** {id="classes-tester-et-d-pendances_1"}

Voici le code que vous allez tester. Vous n'avez pas besoin de le modifier.

##### **Contrôleur à Tester : `ProductController.java`**
```java
package com.example.ecommerce.controller;

import com.example.ecommerce.dto.ProductDTO;
import com.example.ecommerce.service.ProductService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService productService;

    @GetMapping
    public List<ProductDTO> getAllProducts() {
        return productService.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<ProductDTO> getProductById(@PathVariable String id) {
        return ResponseEntity.ok(productService.findById(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ProductDTO createProduct(@Valid @RequestBody ProductDTO productDTO) {
        return productService.createProduct(productDTO);
    }
}
```

##### **Dépendances (DTO, Service, Exceptions)**
*Ces classes sont nécessaires pour le contexte, mais le service sera mocké.*
```java
// DTO avec validation
public class ProductDTO {
    private String id;
    
    @NotBlank(message = "Le nom ne peut pas être vide.")
    @Size(min = 3)
    private String name;

    @NotNull
    @Positive(message = "Le prix doit être positif.")
    private BigDecimal price;
    // Getters & Setters...
}

// Service (sera mocké)
@Service
public class ProductService {
    public List<ProductDTO> findAll() { /*...*/ return null; }
    public ProductDTO findById(String id) { /*...*/ return null; }
    public ProductDTO createProduct(ProductDTO dto) { /*...*/ return null; }
}

// Exceptions (qui doivent être gérées par un @ControllerAdvice non montré ici)
public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) { super(message); }
}
```

---

#### **Correction de l'Exercice** {collapsible='true' id="correction-de-l-exercice_1"}

Voici la classe de test complète, `ProductControllerTest`, qui implémente les trois scénarios demandés.

**`src/test/java/com/example/ecommerce/controller/ProductControllerTest.java`**
```java
package com.example.ecommerce.controller;

import com.example.ecommerce.dto.ProductDTO;
import com.example.ecommerce.exception.ProductNotFoundException;
import com.example.ecommerce.service.ProductService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.List;

import static org.hamcrest.Matchers.hasSize;
import static org.hamcrest.Matchers.is;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

// 1. On spécifie quel contrôleur on veut tester.
//    Spring ne chargera que ce contrôleur et l'infrastructure web nécessaire.
@WebMvcTest(ProductController.class)
@DisplayName("Tests d'intégration pour ProductController")
class ProductControllerTest {

    // 2. MockMvc est l'outil principal pour simuler des requêtes HTTP.
    //    Il est injecté automatiquement par Spring.
    @Autowired
    private MockMvc mockMvc;

    // 3. On utilise @MockBean pour créer un mock du ProductService.
    //    Ce mock remplacera le vrai bean ProductService dans le contexte de test.
    @MockBean
    private ProductService productService;

    // 4. ObjectMapper est utile pour convertir nos objets Java en chaînes JSON.
    @Autowired
    private ObjectMapper objectMapper;

    @Test
    @DisplayName("GET /api/products doit retourner la liste des produits et le statut 200 OK")
    void shouldFetchAllProducts_andReturn200() throws Exception {
        // --- ARRANGE ---
        ProductDTO product = new ProductDTO();
        product.setId("prod-1");
        product.setName("Cafetière");
        product.setPrice(new BigDecimal("79.99"));
        List<ProductDTO> allProducts = Collections.singletonList(product);

        // On configure le mock : quand productService.findAll() est appelé, on retourne notre liste.
        when(productService.findAll()).thenReturn(allProducts);

        // --- ACT & ASSERT ---
        mockMvc.perform(get("/api/products"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$", hasSize(1)))
            .andExpect(jsonPath("$[0].name", is("Cafetière")));
    }

    @Test
    @DisplayName("POST /api/products doit retourner 400 Bad Request si le nom est vide")
    void shouldReturnBadRequest_whenCreatingProductWithEmptyName() throws Exception {
        // --- ARRANGE ---
        ProductDTO invalidProduct = new ProductDTO();
        invalidProduct.setName(""); // Nom invalide
        invalidProduct.setPrice(new BigDecimal("10.00"));

        // --- ACT & ASSERT ---
        mockMvc.perform(post("/api/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(invalidProduct))) // On envoie le JSON invalide
            .andExpect(status().isBadRequest());

        // On vérifie que la méthode du service n'a JAMAIS été appelée,
        // car la validation doit échouer avant.
        verify(productService, never()).createProduct(any(ProductDTO.class));
    }

    @Test
    @DisplayName("GET /api/products/{id} doit retourner 404 Not Found si le produit n'existe pas")
    void shouldReturnNotFound_whenProductDoesNotExist() throws Exception {
        // --- ARRANGE ---
        String nonExistentId = "non-existent-id";
        
        // On configure le mock : quand findById est appelé avec cet ID,
        // il doit lever notre exception métier.
        when(productService.findById(nonExistentId))
            .thenThrow(new ProductNotFoundException("Produit non trouvé"));

        // --- ACT & ASSERT ---
        mockMvc.perform(get("/api/products/{id}", nonExistentId))
            .andExpect(status().isNotFound());
    }
}
```

##### **Points Clés de la Correction**

1.  **`@WebMvcTest(ProductController.class)` :** C'est la clé. On dit à Spring "Ne charge que ce qui est nécessaire pour tester `ProductController`". C'est beaucoup plus rapide que `@SpringBootTest`.
2.  **`@MockBean` :** Cette annotation est spécifique aux tests Spring. Elle crée un mock Mockito et l'enregistre dans le contexte de l'application de test, remplaçant toute implémentation réelle du `ProductService`.
3.  **`MockMvc` :** C'est notre client HTTP. `perform()` envoie la requête, et `andExpect()` effectue les assertions sur la réponse.
4.  **`objectMapper` :** Un utilitaire fourni par Spring pour convertir facilement un objet Java en `String` JSON, ce qui est nécessaire pour le corps des requêtes `POST`.
5.  **Vérification des interactions (`verify`) :** Le test de validation illustre un point très important. On vérifie non seulement la réponse (`400 Bad Request`), mais aussi qu'un certain code (le service) n'a *pas* été exécuté. Cela confirme que notre couche de validation a bien fait son travail de "garde du corps".

---

### Exercice de Test d'Intégration : Validation de la Couche Repository avec Testcontainers

Cet exercice se concentre sur le test de la couche d'accès aux données. L'objectif est de valider que notre `MongoRepository`, y compris ses requêtes personnalisées (query methods), fonctionne correctement lorsqu'il est connecté à une **véritable base de données MongoDB**, démarrée à la volée dans un conteneur Docker.

#### **Contexte** {id="contexte_2"}

Nous travaillons sur une API pour un site d'avis de films. Nous avons une entité `Movie` et un `MovieRepository`. En plus des opérations CRUD de base, nous avons besoin de requêtes spécifiques, par exemple, pour trouver tous les films d'un réalisateur donné ou les films sortis après une certaine année. Votre mission est de créer les tests pour valider que ces requêtes se comportent comme attendu.

---

#### **Énoncé de l'Exercice** {id="nonc-de-l-exercice_2"}

1.  **Objectif :** Écrire une classe de test d'intégration pour `MovieRepository` en utilisant `@DataMongoTest` et `@Testcontainers`.

2.  **Prérequis :** Assurez-vous d'avoir Docker installé et en cours d'exécution sur votre machine.

3.  **Dépendances à ajouter :** Ajoutez les dépendances Maven nécessaires pour `testcontainers-mongodb` et `testcontainers-junit-jupiter` dans votre `pom.xml`.

4.  **Scénarios à tester :**
    *   **Test de persistance de base :** Vérifier qu'un film sauvegardé via `repository.save()` peut être retrouvé correctement avec `repository.findById()`.
    *   **Test d'une Query Method (recherche simple) :**
        *   Implémenter la query method `List<Movie> findByDirector(String director);` dans l'interface `MovieRepository`.
        *   Écrire un test qui insère plusieurs films, dont certains du même réalisateur, puis qui appelle cette méthode et vérifie qu'elle retourne uniquement les bons films.
    *   **Test d'une Query Method (recherche avec condition numérique) :**
        *   Implémenter la query method `List<Movie> findByReleaseYearGreaterThan(int year);`.
        *   Écrire un test qui insère des films de différentes années, appelle cette méthode et vérifie que seuls les films sortis *après* l'année spécifiée sont retournés.

---

#### **Classes à Tester et Dépendances** {id="classes-tester-et-d-pendances_2"}

Voici le code que vous allez utiliser et tester.

#### **Entité MongoDB : `Movie.java`**
```java
package com.example.movies.model;

import lombok.Data;
import lombok.NoArgsConstructor;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Data
@NoArgsConstructor
@Document(collection = "movies")
public class Movie {
    @Id
    private String id;
    private String title;
    private String director;
    private int releaseYear;
    private double rating;

    public Movie(String title, String director, int releaseYear, double rating) {
        this.title = title;
        this.director = director;
        this.releaseYear = releaseYear;
        this.rating = rating;
    }
}
```

##### **Repository à Tester : `MovieRepository.java`**

*C'est ce fichier que vous devrez modifier pour ajouter les query methods.*

```java
package com.example.movies.repository;

import com.example.movies.model.Movie;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface MovieRepository extends MongoRepository<Movie, String> {
    
    // TODO: Méthode à ajouter pour le scénario 2
    // List<Movie> findByDirector(String director);

    // TODO: Méthode à ajouter pour le scénario 3
    // List<Movie> findByReleaseYearGreaterThan(int year);
}
```

---

#### **Correction de l'Exercice** {collapsible='true' id="correction-de-l-exercice_2"}

Voici la solution complète, incluant les dépendances Maven, les modifications du Repository et la classe de test finale.

##### **1. Dépendances Maven (`pom.xml`)**

Assurez-vous que ces dépendances sont dans la section `<dependencies>` de votre `pom.xml` (avec la portée `test`).

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>mongodb</artifactId>
    <version>1.17.6</version> <!-- Utilisez une version récente -->
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>1.17.6</version>
    <scope>test</scope>
</dependency>
```

##### **2. Modification du `MovieRepository`**

On ajoute simplement les deux méthodes demandées. Spring Data se chargera de générer l'implémentation.

```java
package com.example.movies.repository;

import com.example.movies.model.Movie;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface MovieRepository extends MongoRepository<Movie, String> {
    
    List<Movie> findByDirector(String director);

    List<Movie> findByReleaseYearGreaterThan(int year);
}
```

##### **3. Classe de Test : `MovieRepositoryTest.java`**

C'est le cœur de l'exercice. Cette classe met en place le conteneur Docker, configure Spring pour s'y connecter, et implémente les tests.

**`src/test/java/com/example/movies/repository/MovieRepositoryTest.java`**

```java
package com.example.movies.repository;

import com.example.movies.model.Movie;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.data.mongo.DataMongoTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.MongoDBContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat; // On utilise AssertJ pour des assertions fluides

// 1. @DataMongoTest : charge uniquement la configuration de persistance MongoDB.
@DataMongoTest
// 2. @Testcontainers : active la gestion des conteneurs par JUnit 5.
@Testcontainers
@DisplayName("Tests d'intégration pour MovieRepository")
class MovieRepositoryTest {

    // 3. @Container : JUnit va démarrer ce conteneur avant les tests et l'arrêter après.
    @Container
    static MongoDBContainer mongoDBContainer = new MongoDBContainer("mongo:6.0");

    // 4. @DynamicPropertySource : cette méthode magique permet de surcharger les propriétés
    //    de Spring au moment de l'exécution, pour lui donner l'URL de notre conteneur.
    @DynamicPropertySource
    static void setProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.data.mongodb.uri", mongoDBContainer::getReplicaSetUrl);
    }

    // 5. On peut maintenant injecter notre repository. Il sera connecté à la BDD Docker.
    @Autowired
    private MovieRepository movieRepository;

    @BeforeEach
    void setUp() {
        // Optionnel mais bonne pratique : insérer des données communes
        movieRepository.save(new Movie("Inception", "Christopher Nolan", 2010, 8.8));
        movieRepository.save(new Movie("The Dark Knight", "Christopher Nolan", 2008, 9.0));
        movieRepository.save(new Movie("Pulp Fiction", "Quentin Tarantino", 1994, 8.9));
    }

    @AfterEach
    void cleanUp() {
        // TRÈS IMPORTANT : on vide la collection après chaque test pour garantir leur isolation.
        this.movieRepository.deleteAll();
    }
    
    @Test
    @DisplayName("Doit sauvegarder un film et le retrouver par son ID")
    void shouldSaveAndFindMovieById() {
        // ARRANGE : Données déjà insérées par le setUp
        // ACT
        List<Movie> nolanMovies = movieRepository.findByDirector("Christopher Nolan");
        String movieId = nolanMovies.get(0).getId();
        Optional<Movie> foundMovie = movieRepository.findById(movieId);
        
        // ASSERT
        assertThat(foundMovie).isPresent();
        assertThat(foundMovie.get().getId()).isEqualTo(movieId);
    }

    @Test
    @DisplayName("Doit trouver tous les films d'un réalisateur spécifique")
    void shouldFindByDirector() {
        // ARRANGE : Données déjà insérées par le setUp
        // ACT
        List<Movie> nolanMovies = movieRepository.findByDirector("Christopher Nolan");
        List<Movie> tarantinoMovies = movieRepository.findByDirector("Quentin Tarantino");

        // ASSERT
        assertThat(nolanMovies).hasSize(2);
        assertThat(tarantinoMovies).hasSize(1);
        assertThat(tarantinoMovies.get(0).getTitle()).isEqualTo("Pulp Fiction");
    }

    @Test
    @DisplayName("Doit trouver les films sortis après une certaine année")
    void shouldFindByReleaseYearGreaterThan() {
        // ARRANGE : Données déjà insérées par le setUp
        // ACT
        List<Movie> moviesAfter2000 = movieRepository.findByReleaseYearGreaterThan(2000);

        // ASSERT
        assertThat(moviesAfter2000).hasSize(2);
        // On vérifie que les titres sont les bons pour être sûr
        assertThat(moviesAfter2000)
                .extracting(Movie::getTitle)
                .containsExactlyInAnyOrder("Inception", "The Dark Knight");
    }
}
```

##### **Points Clés de la Correction** {id="points-cl-s-de-la-correction_1"}

1.  **Le cycle de vie de Testcontainers :** JUnit, grâce à `@Testcontainers` et `@Container`, va :
    *   Démarrer le conteneur MongoDB **une seule fois** avant tous les tests de la classe.
    *   Exécuter `@DynamicPropertySource` pour configurer Spring.
    *   Exécuter les tests.
    *   Arrêter le conteneur à la fin de tous les tests.
2.  **L'isolation des tests :** Bien que le conteneur soit partagé par tous les tests de la classe (pour des raisons de performance), la méthode `@AfterEach` avec `deleteAll()` garantit que chaque méthode `@Test` s'exécute dans un état propre, sans être influencée par les tests précédents. C'est un principe fondamental.
3.  **La puissance de Spring Data :** On voit ici que les `query methods` comme `findByDirector` et `findByReleaseYearGreaterThan` fonctionnent "out-of-the-box" sans aucune configuration supplémentaire. Ce test prouve que Spring Data les traduit correctement en requêtes MongoDB.
4.  **Assertions fluides avec AssertJ :** L'utilisation de `assertThat()` rend les assertions beaucoup plus lisibles et expressives (`.hasSize()`, `.extracting()`, `.containsExactlyInAnyOrder()`).


---

## 6. Couverture de Code avec Jacoco

Comment savoir si nos tests sont suffisants ? La **couverture de code** est une métrique qui nous dit quel pourcentage de notre code source a été exécuté par nos tests. Jacoco (Java Code Coverage) est l'outil standard pour cela.

<procedure title="Configuration et Utilisation de Jacoco">


<step>
        <b>Configurer le plugin Maven</b>
        <p>
        Ajoutez le plugin Jacoco à la section <code>&lt;build&gt;&lt;plugins&gt;</code> de votre <code>pom.xml</code>.
        </p>

```xml
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.10</version>
            <executions>
                <execution>
                    <goals>
                        <goal>prepare-agent</goal>
                    </goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals>
                        <goal>report</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
```

</step>
    <step>
        <b>Lancer les tests et générer le rapport</b>
        <p>
        Exécutez la commande Maven pour lancer les tests. Le plugin Jacoco s'exécutera automatiquement.
        </p>

```bash
        mvn clean verify
```

</step>
    <step>
        <b>Consulter le rapport</b>
        <p>
        Après l'exécution, ouvrez le fichier <code>target/site/jacoco/index.html</code> dans votre navigateur. Vous verrez un rapport détaillé, ligne par ligne, avec un code couleur :
        </p>
        <ul>
            <li><b>Vert :</b> Ligne couverte par un test.</li>
            <li><b>Jaune :</b> Ligne partiellement couverte (ex: un <code>if</code> sans <code>else</code> testé).</li>
            <li><b>Rouge :</b> Ligne non couverte.</li>
        </ul>
        <br/>


![jacoco-report.png](jacoco-report.png)
</step>
</procedure>

<br/>

> **Attention :** Viser 100% de couverture est souvent contre-productif. Une couverture de **70-80%** sur la logique métier critique est un excellent objectif. La couverture est un indicateur, pas une fin en soi. Un code 100% couvert peut toujours être bugué si les `Asserts` sont mauvais.

---

## TP 7 : Mettre en Place une Stratégie de Test Complète

Nous allons ajouter les tests essentiels à notre projet "Gestionnaire de Tâches".

### Étape 1 : Ajouter les dépendances de test
Dans votre `pom.xml`, assurez-vous d'avoir les dépendances `spring-boot-starter-test` (qui inclut JUnit, Mockito, AssertJ) et ajoutez celles pour TestContainers.

```xml
<!-- Tests unitaires et d'intégration -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
        
<!-- Tests Spring Security (pour tester les endpoints protégés) -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Testcontainers — MongoDB pour les tests d'intégration -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>mongodb</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

Ajouter également cette entrée dans le BOM (dependenciesManagement) :

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers-bom</artifactId>
    <version>1.20.4</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
```

### Étape 2 : Tester unitairement le Service (Cas de Succès et Cas d'Erreur)
Créez la classe `TaskServiceTest` complète avec :
- Un test qui vérifie que `createTask` crée bien une tâche et la sauvegarde.
- Un test qui vérifie que `findTaskById` lève bien une `ResourceNotFoundException` lorsque le repository retourne un `Optional.empty()`.
- Un test qui vérifie que `getAllTasks` retourne bien la liste des tâches.

### Étape 3 : Tester le Contrôleur (Succès et Validation)
Créez la classe `TaskControllerTest` complète avec :
- Un test GET qui vérifie la récupération de toutes les tâches.
- Un test POST qui envoie un JSON avec un titre vide et vérifie le statut `400 Bad Request`.
- Un test GET par ID qui vérifie le 404 quand la tâche n'existe pas.

### Étape 4 : Tester le Repository
Créez la classe `TaskRepositoryTest` avec TestContainers pour vérifier que la persistance avec une base de données Docker fonctionne.

### Correction TP 7 {collapsible='true'}

#### Étape 1 : Dépendances (`pom.xml`)

Votre section `<dependencies>` doit contenir :

```xml
<!-- Tests unitaires et d'intégration -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Tests Spring Security (pour tester les endpoints protégés) -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Testcontainers — MongoDB pour les tests d'intégration -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>mongodb</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

#### Étape 2 : Test unitaire complet de `TaskService`

**`src/test/java/com/example/doitnow/service/TaskServiceTest.java`**

```java
package com.example.doitnow.service;

import com.example.doitnow.dto.CreateTaskDTO;
import com.example.doitnow.dto.TaskDTO;
import com.example.doitnow.exception.ResourceNotFoundException;
import com.example.doitnow.model.Task;
import com.example.doitnow.repository.TaskRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.Captor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Tests unitaires pour TaskService")
class TaskServiceTest {

    @Mock
    private TaskRepository taskRepository;

    @InjectMocks
    private TaskService taskService;

    @Captor
    private ArgumentCaptor<Task> taskCaptor;

    private Task task1;
    private Task task2;
    private CreateTaskDTO createTaskDTO;

    @BeforeEach
    void setUp() {
        // Préparation des données de test communes
        task1 = new Task();
        task1.setId("task-1");
        task1.setTitle("Première tâche");
        task1.setDescription("Description de la première tâche");
        task1.setCompleted(false);

        task2 = new Task();
        task2.setId("task-2");
        task2.setTitle("Deuxième tâche");
        task2.setDescription("Description de la deuxième tâche");
        task2.setCompleted(true);

        createTaskDTO = new CreateTaskDTO();
        createTaskDTO.setTitle("Nouvelle tâche");
        createTaskDTO.setDescription("Description de la nouvelle tâche");
    }

    // =====================================================
    // Tests pour createTask()
    // =====================================================
    @Nested
    @DisplayName("Tests de createTask()")
    class CreateTaskTests {

        @Test
        @DisplayName("Doit créer une tâche avec succès et retourner un DTO valide")
        void shouldCreateTaskSuccessfully() {
            // ARRANGE
            Task savedTask = new Task();
            savedTask.setId("new-id-123");
            savedTask.setTitle("Nouvelle tâche");
            savedTask.setDescription("Description de la nouvelle tâche");
            savedTask.setCompleted(false);

            when(taskRepository.save(any(Task.class))).thenReturn(savedTask);

            // ACT
            TaskDTO result = taskService.createTask(createTaskDTO);

            // ASSERT
            assertNotNull(result);
            assertEquals("new-id-123", result.getId());
            assertEquals("Nouvelle tâche", result.getTitle());
            assertEquals("Description de la nouvelle tâche", result.getDescription());
            assertFalse(result.isCompleted());

            // Vérifier que save a été appelée exactement 1 fois
            verify(taskRepository, times(1)).save(any(Task.class));
        }

        @Test
        @DisplayName("Doit sauvegarder une tâche non-complétée par défaut")
        void shouldSaveTaskAsNotCompletedByDefault() {
            // ARRANGE
            when(taskRepository.save(any(Task.class))).thenAnswer(inv -> inv.getArgument(0));

            // ACT
            taskService.createTask(createTaskDTO);

            // ASSERT : capturer l'argument passé à save()
            verify(taskRepository).save(taskCaptor.capture());
            Task capturedTask = taskCaptor.getValue();

            assertFalse(capturedTask.isCompleted(),
                "Une tâche nouvellement créée ne doit pas être complétée");
            assertEquals("Nouvelle tâche", capturedTask.getTitle());
            assertEquals("Description de la nouvelle tâche", capturedTask.getDescription());
        }
    }

    // =====================================================
    // Tests pour findTaskById()
    // =====================================================
    @Nested
    @DisplayName("Tests de findTaskById()")
    class FindTaskByIdTests {

        @Test
        @DisplayName("Doit retourner la tâche quand elle existe")
        void shouldReturnTaskWhenFound() {
            // ARRANGE
            when(taskRepository.findById("task-1")).thenReturn(Optional.of(task1));

            // ACT
            TaskDTO result = taskService.findTaskById("task-1");

            // ASSERT
            assertNotNull(result);
            assertEquals("task-1", result.getId());
            assertEquals("Première tâche", result.getTitle());
            verify(taskRepository, times(1)).findById("task-1");
        }

        @Test
        @DisplayName("Doit lever ResourceNotFoundException quand la tâche n'existe pas")
        void shouldThrowExceptionWhenTaskNotFound() {
            // ARRANGE
            when(taskRepository.findById("non-existent-id")).thenReturn(Optional.empty());

            // ACT & ASSERT
            ResourceNotFoundException exception = assertThrows(
                ResourceNotFoundException.class,
                () -> taskService.findTaskById("non-existent-id")
            );

            // Vérifier le message de l'exception
            assertTrue(exception.getMessage().contains("non-existent-id"));

            // Vérifier que findById a bien été appelée
            verify(taskRepository, times(1)).findById("non-existent-id");
        }
    }

    // =====================================================
    // Tests pour getAllTasks()
    // =====================================================
    @Nested
    @DisplayName("Tests de getAllTasks()")
    class GetAllTasksTests {

        @Test
        @DisplayName("Doit retourner la liste de toutes les tâches")
        void shouldReturnAllTasks() {
            // ARRANGE
            when(taskRepository.findAll()).thenReturn(Arrays.asList(task1, task2));

            // ACT
            List<TaskDTO> results = taskService.getAllTasks();

            // ASSERT
            assertNotNull(results);
            assertEquals(2, results.size());
            assertEquals("Première tâche", results.get(0).getTitle());
            assertEquals("Deuxième tâche", results.get(1).getTitle());
            verify(taskRepository, times(1)).findAll();
        }

        @Test
        @DisplayName("Doit retourner une liste vide quand il n'y a aucune tâche")
        void shouldReturnEmptyListWhenNoTasks() {
            // ARRANGE
            when(taskRepository.findAll()).thenReturn(List.of());

            // ACT
            List<TaskDTO> results = taskService.getAllTasks();

            // ASSERT
            assertNotNull(results);
            assertTrue(results.isEmpty());
            verify(taskRepository, times(1)).findAll();
        }
    }

    // =====================================================
    // Tests pour deleteTask()
    // =====================================================
    @Nested
    @DisplayName("Tests de deleteTask()")
    class DeleteTaskTests {

        @Test
        @DisplayName("Doit supprimer la tâche quand elle existe")
        void shouldDeleteTaskWhenExists() {
            // ARRANGE
            when(taskRepository.existsById("task-1")).thenReturn(true);
            doNothing().when(taskRepository).deleteById("task-1");

            // ACT
            taskService.deleteTask("task-1");

            // ASSERT
            verify(taskRepository, times(1)).existsById("task-1");
            verify(taskRepository, times(1)).deleteById("task-1");
        }

        @Test
        @DisplayName("Doit lever ResourceNotFoundException si la tâche n'existe pas")
        void shouldThrowExceptionWhenDeletingNonExistentTask() {
            // ARRANGE
            when(taskRepository.existsById("non-existent")).thenReturn(false);

            // ACT & ASSERT
            assertThrows(
                ResourceNotFoundException.class,
                () -> taskService.deleteTask("non-existent")
            );

            // Vérifier que deleteById n'a JAMAIS été appelée
            verify(taskRepository, never()).deleteById(anyString());
        }
    }
}
```

#### Étape 3 : Test complet du `TaskController`

**`src/test/java/com/example/doitnow/controller/TaskControllerTest.java`**

```java
package com.example.doitnow.controller;

import com.example.doitnow.dto.CreateTaskDTO;
import com.example.doitnow.dto.TaskDTO;
import com.example.doitnow.exception.ResourceNotFoundException;
import com.example.doitnow.service.TaskService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.hamcrest.Matchers.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(TaskController.class)
@DisplayName("Tests d'intégration pour TaskController")
class TaskControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private TaskService taskService;

    @Autowired
    private ObjectMapper objectMapper;

    private TaskDTO taskDTO1;
    private TaskDTO taskDTO2;

    @BeforeEach
    void setUp() {
        taskDTO1 = new TaskDTO();
        taskDTO1.setId("task-1");
        taskDTO1.setTitle("Première tâche");
        taskDTO1.setDescription("Description 1");
        taskDTO1.setCompleted(false);

        taskDTO2 = new TaskDTO();
        taskDTO2.setId("task-2");
        taskDTO2.setTitle("Deuxième tâche");
        taskDTO2.setDescription("Description 2");
        taskDTO2.setCompleted(true);
    }

    // =====================================================
    // Tests GET /api/tasks
    // =====================================================
    @Nested
    @DisplayName("GET /api/tasks")
    class GetAllTasksTests {

        @Test
        @DisplayName("Doit retourner 200 OK avec la liste des tâches")
        void shouldReturnAllTasks() throws Exception {
            // ARRANGE
            List<TaskDTO> tasks = Arrays.asList(taskDTO1, taskDTO2);
            when(taskService.getAllTasks()).thenReturn(tasks);

            // ACT & ASSERT
            mockMvc.perform(get("/api/tasks"))
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$", hasSize(2)))
                .andExpect(jsonPath("$[0].id", is("task-1")))
                .andExpect(jsonPath("$[0].title", is("Première tâche")))
                .andExpect(jsonPath("$[0].completed", is(false)))
                .andExpect(jsonPath("$[1].id", is("task-2")))
                .andExpect(jsonPath("$[1].title", is("Deuxième tâche")))
                .andExpect(jsonPath("$[1].completed", is(true)));
        }

        @Test
        @DisplayName("Doit retourner 200 OK avec une liste vide")
        void shouldReturnEmptyList() throws Exception {
            // ARRANGE
            when(taskService.getAllTasks()).thenReturn(Collections.emptyList());

            // ACT & ASSERT
            mockMvc.perform(get("/api/tasks"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$", hasSize(0)));
        }
    }

    // =====================================================
    // Tests GET /api/tasks/{id}
    // =====================================================
    @Nested
    @DisplayName("GET /api/tasks/{id}")
    class GetTaskByIdTests {

        @Test
        @DisplayName("Doit retourner 200 OK avec la tâche demandée")
        void shouldReturnTaskById() throws Exception {
            // ARRANGE
            when(taskService.findTaskById("task-1")).thenReturn(taskDTO1);

            // ACT & ASSERT
            mockMvc.perform(get("/api/tasks/{id}", "task-1"))
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$.id", is("task-1")))
                .andExpect(jsonPath("$.title", is("Première tâche")))
                .andExpect(jsonPath("$.description", is("Description 1")))
                .andExpect(jsonPath("$.completed", is(false)));
        }

        @Test
        @DisplayName("Doit retourner 404 Not Found quand la tâche n'existe pas")
        void shouldReturn404WhenTaskNotFound() throws Exception {
            // ARRANGE
            when(taskService.findTaskById("non-existent"))
                .thenThrow(new ResourceNotFoundException("Tâche non trouvée"));

            // ACT & ASSERT
            mockMvc.perform(get("/api/tasks/{id}", "non-existent"))
                .andExpect(status().isNotFound());
        }
    }

    // =====================================================
    // Tests POST /api/tasks
    // =====================================================
    @Nested
    @DisplayName("POST /api/tasks")
    class CreateTaskTests {

        @Test
        @DisplayName("Doit retourner 201 Created avec la tâche créée")
        void shouldCreateTaskAndReturn201() throws Exception {
            // ARRANGE
            CreateTaskDTO createDTO = new CreateTaskDTO();
            createDTO.setTitle("Nouvelle tâche");
            createDTO.setDescription("Description");

            TaskDTO createdTask = new TaskDTO();
            createdTask.setId("new-id");
            createdTask.setTitle("Nouvelle tâche");
            createdTask.setDescription("Description");
            createdTask.setCompleted(false);

            when(taskService.createTask(any(CreateTaskDTO.class))).thenReturn(createdTask);

            // ACT & ASSERT
            mockMvc.perform(post("/api/tasks")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(createDTO)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id", is("new-id")))
                .andExpect(jsonPath("$.title", is("Nouvelle tâche")))
                .andExpect(jsonPath("$.completed", is(false)));

            verify(taskService, times(1)).createTask(any(CreateTaskDTO.class));
        }

        @Test
        @DisplayName("Doit retourner 400 Bad Request quand le titre est vide")
        void shouldReturnBadRequestWhenTitleIsEmpty() throws Exception {
            // ARRANGE
            String invalidJson = "{\"title\":\"\", \"description\":\"some description\"}";

            // ACT & ASSERT
            mockMvc.perform(post("/api/tasks")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(invalidJson))
                .andExpect(status().isBadRequest());

            // Le service ne doit JAMAIS être appelé si la validation échoue
            verify(taskService, never()).createTask(any());
        }

        @Test
        @DisplayName("Doit retourner 400 Bad Request quand le corps est vide")
        void shouldReturnBadRequestWhenBodyIsEmpty() throws Exception {
            // ACT & ASSERT
            mockMvc.perform(post("/api/tasks")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content("{}"))
                .andExpect(status().isBadRequest());

            verify(taskService, never()).createTask(any());
        }
    }

    // =====================================================
    // Tests DELETE /api/tasks/{id}
    // =====================================================
    @Nested
    @DisplayName("DELETE /api/tasks/{id}")
    class DeleteTaskTests {

        @Test
        @DisplayName("Doit retourner 204 No Content quand la tâche est supprimée")
        void shouldReturn204WhenTaskDeleted() throws Exception {
            // ARRANGE
            doNothing().when(taskService).deleteTask("task-1");

            // ACT & ASSERT
            mockMvc.perform(delete("/api/tasks/{id}", "task-1"))
                .andExpect(status().isNoContent());

            verify(taskService, times(1)).deleteTask("task-1");
        }

        @Test
        @DisplayName("Doit retourner 404 Not Found quand la tâche n'existe pas")
        void shouldReturn404WhenDeletingNonExistentTask() throws Exception {
            // ARRANGE
            doThrow(new ResourceNotFoundException("Tâche non trouvée"))
                .when(taskService).deleteTask("non-existent");

            // ACT & ASSERT
            mockMvc.perform(delete("/api/tasks/{id}", "non-existent"))
                .andExpect(status().isNotFound());
        }
    }
}
```

#### Étape 4 : Test complet du `TaskRepository`

**`src/test/java/com/example/doitnow/repository/TaskRepositoryTest.java`**

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.Task;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.data.mongo.DataMongoTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.MongoDBContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;

@DataMongoTest
@Testcontainers
@DisplayName("Tests d'intégration pour TaskRepository")
class TaskRepositoryTest {

    @Container
    static MongoDBContainer mongoDBContainer = new MongoDBContainer("mongo:6.0");

    @DynamicPropertySource
    static void setProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.data.mongodb.uri", mongoDBContainer::getReplicaSetUrl);
    }

    @Autowired
    private TaskRepository taskRepository;

    private Task task1;
    private Task task2;
    private Task task3;

    @BeforeEach
    void setUp() {
        // Insertion de données de test
        task1 = new Task();
        task1.setTitle("Tâche à faire");
        task1.setDescription("Description tâche 1");
        task1.setCompleted(false);
        task1 = taskRepository.save(task1);

        task2 = new Task();
        task2.setTitle("Tâche terminée");
        task2.setDescription("Description tâche 2");
        task2.setCompleted(true);
        task2 = taskRepository.save(task2);

        task3 = new Task();
        task3.setTitle("Autre tâche à faire");
        task3.setDescription("Description tâche 3");
        task3.setCompleted(false);
        task3 = taskRepository.save(task3);
    }

    @AfterEach
    void cleanUp() {
        taskRepository.deleteAll();
    }

    @Test
    @DisplayName("Doit sauvegarder une tâche et lui attribuer un ID")
    void shouldSaveTaskAndGenerateId() {
        // ARRANGE
        Task newTask = new Task();
        newTask.setTitle("Tâche de test");
        newTask.setDescription("Description test");
        newTask.setCompleted(false);

        // ACT
        Task saved = taskRepository.save(newTask);

        // ASSERT
        assertThat(saved.getId()).isNotNull().isNotBlank();
        assertThat(saved.getTitle()).isEqualTo("Tâche de test");
    }

    @Test
    @DisplayName("Doit retrouver une tâche par son ID")
    void shouldFindTaskById() {
        // ACT
        Optional<Task> found = taskRepository.findById(task1.getId());

        // ASSERT
        assertThat(found).isPresent();
        assertThat(found.get().getTitle()).isEqualTo("Tâche à faire");
        assertThat(found.get().getDescription()).isEqualTo("Description tâche 1");
    }

    @Test
    @DisplayName("Doit retourner un Optional vide pour un ID inexistant")
    void shouldReturnEmptyForNonExistentId() {
        // ACT
        Optional<Task> found = taskRepository.findById("id-qui-nexiste-pas");

        // ASSERT
        assertThat(found).isEmpty();
    }

    @Test
    @DisplayName("Doit retourner toutes les tâches")
    void shouldFindAllTasks() {
        // ACT
        List<Task> allTasks = taskRepository.findAll();

        // ASSERT
        assertThat(allTasks).hasSize(3);
        assertThat(allTasks)
            .extracting(Task::getTitle)
            .containsExactlyInAnyOrder(
                "Tâche à faire",
                "Tâche terminée",
                "Autre tâche à faire"
            );
    }

    @Test
    @DisplayName("Doit supprimer une tâche par son ID")
    void shouldDeleteTaskById() {
        // ACT
        taskRepository.deleteById(task1.getId());

        // ASSERT
        Optional<Task> deleted = taskRepository.findById(task1.getId());
        assertThat(deleted).isEmpty();

        List<Task> remaining = taskRepository.findAll();
        assertThat(remaining).hasSize(2);
    }

    @Test
    @DisplayName("Doit mettre à jour une tâche existante")
    void shouldUpdateExistingTask() {
        // ARRANGE
        task1.setTitle("Titre modifié");
        task1.setCompleted(true);

        // ACT
        Task updated = taskRepository.save(task1);

        // ASSERT
        assertThat(updated.getId()).isEqualTo(task1.getId());
        assertThat(updated.getTitle()).isEqualTo("Titre modifié");
        assertThat(updated.isCompleted()).isTrue();

        // Vérifier en re-lisant depuis la base
        Optional<Task> fromDb = taskRepository.findById(task1.getId());
        assertThat(fromDb).isPresent();
        assertThat(fromDb.get().getTitle()).isEqualTo("Titre modifié");
    }

    @Test
    @DisplayName("Doit compter le nombre total de tâches")
    void shouldCountTasks() {
        // ACT
        long count = taskRepository.count();

        // ASSERT
        assertThat(count).isEqualTo(3);
    }
}
```

---

## Auto-évaluation

<tabs>
<tab title="Questions">

<h3>Questions ouvertes</h3>

1.  Quelle est la différence fondamentale entre un test unitaire et un test d'intégration dans le contexte de Spring Boot ?
2.  Pourquoi est-il crucial de "mocker" les dépendances (comme les repositories) lors des tests unitaires d'un service ?

<h3>Questions à choix multiple</h3>

3.  Quelle annotation utiliser pour tester uniquement la couche web (contrôleurs REST) sans charger toute l'application ?
    *   a) `@SpringBootTest`
    *   b) `@WebMvcTest`
    *   c) `@DataMongoTest`
    *   d) `@Test`

4.  Dans le pattern Arrange-Act-Assert, que fait-on dans la partie "Act" ?
    *   a) On prépare les objets et les mocks.
    *   b) On vérifie que le résultat est correct.
    *   c) On appelle la méthode que l'on souhaite tester.
    *   d) On configure le contexte de test.

5.  Quel est le principal avantage de TestContainers par rapport à une base de données en mémoire comme H2 (pour du SQL) ?
    *   a) C'est beaucoup plus rapide.
    *   b) C'est plus facile à configurer.
    *   c) Il ne nécessite pas Docker.
    *   d) Il permet de tester avec la même technologie de base de données que celle utilisée en production.
</tab>
<tab title="Corrections">
<h3>Réponses aux questions ouvertes</h3>
<ol>
<li>
La différence fondamentale réside dans la <strong>portée</strong> et l'<strong>isolation</strong>.
<ul>
<li>
Un <strong>test unitaire</strong> se concentre sur un seul composant (une classe) en isolation totale. Toutes ses dépendances sont remplacées par des "mocks" (simulacres). Il ne démarre pas le contexte Spring et est très rapide.
</li>
<li>
Un <strong>test d'intégration</strong> vérifie la collaboration entre plusieurs composants. Il démarre un contexte Spring (complet ou partiel) et peut interagir avec de vrais systèmes externes comme une base de données. Il est plus lent mais teste le système dans des conditions plus proches de la réalité.
</li>
</ul>
</li>
<li>
Mocker les dépendances est crucial pour respecter les principes FAST, notamment l'<strong>Isolation</strong> et la <strong>Rapidité</strong>. Si un test de service se connectait à une vraie base de données, il ne serait plus isolé (il dépendrait de l'état de la BDD) et il serait beaucoup plus lent. Le mocking nous permet de contrôler entièrement le comportement des dépendances (ex: "simule que la BDD ne trouve pas cet objet") et de tester la logique du service lui-même, et rien d'autre.
</li>
</ol>
<h3>Réponses aux QCM</h3>
<ol start="3">
<li>
<p>
b) <code>@WebMvcTest</code>
</p>
</li>
<li>
<p>
c) On appelle la méthode que l'on souhaite tester.
</p>
</li>
<li>
<p>
d) Il permet de tester avec la même technologie de base de données que celle utilisée en production.
</p>
</li>
</ol>
</tab>
</tabs>

---

## Conclusion

Vous venez d'ajouter la compétence la plus importante à votre arsenal de développeur : la capacité de prouver que votre code fonctionne et de le protéger contre les régressions futures. Les tests ne sont pas une option ou une perte de temps ; ils sont un investissement dans la qualité et la maintenabilité de votre application.

Vous savez désormais comment tester chaque couche de votre application Spring Boot : la logique métier isolée avec les tests unitaires, et la collaboration des composants avec les tests d'intégration. Vous maîtrisez les outils standards de l'industrie (JUnit, Mockito, Spring Boot Test, TestContainers) et les bonnes pratiques qui feront de vous un développeur fiable et professionnel.

Avec ce savoir, vous êtes non seulement capable de construire des applications, mais aussi de garantir leur pérennité et leur robustesse sur le long terme.

## Questions Techniques pour l'Examen CDA

1.  **Quelle est la différence entre `@Mock` et `@MockBean` ?**
    > `@Mock` est une annotation de Mockito utilisée dans les tests unitaires purs. Elle crée un mock simple. `@MockBean` est une annotation de Spring Boot Test. Elle crée également un mock, mais elle le place dans le contexte d'application de Spring pour le test. Elle remplace tout bean existant du même type. On l'utilise dans les tests d'intégration (comme avec `@WebMvcTest`) pour remplacer une dépendance d'un composant testé (ex: mocker le service dans un test de contrôleur).

2.  **Pourquoi mocker les dépendances lors des tests unitaires ?**
    > Pour garantir l'isolation et la rapidité du test. Le mocking permet de contrôler le comportement des dépendances d'une classe, afin de tester la logique de cette classe de manière prévisible, sans être affecté par des facteurs externes (base de données, service externe...).

3.  **Quelle annotation utiliser pour tester uniquement la couche web (REST controller) ?**
    > `@WebMvcTest`. Elle charge une configuration minimale de Spring MVC, permettant de tester les contrôleurs, la sérialisation JSON, la validation et la gestion des exceptions, sans charger toute l'application.

4.  **Que vérifie-t-on dans un test d'intégration qui utilise `@SpringBootTest` ?**
    > `@SpringBootTest` charge le contexte complet de l'application. On vérifie donc le flux de bout en bout d'une fonctionnalité. Par exemple, on peut simuler un appel HTTP au contrôleur et vérifier que les données ont bien été écrites dans la base de données. On teste la collaboration correcte de toutes les couches (Controller, Service, Repository, DB).

5.  **Proposez une stratégie pour tester l'ensemble des cas d'erreur sur une API.**
    > 1.  **Tests Unitaires (Service) :** Pour chaque méthode du service, tester les cas où des exceptions métier sont levées (ex: `ResourceNotFoundException`). Mocker le repository pour simuler les conditions d'erreur.
    > 2.  **Tests d'Intégration (Controller avec `@WebMvcTest`) :**
          *   Tester les erreurs de validation (400 Bad Request) en envoyant des DTOs invalides.
          *   Tester les erreurs métier (404 Not Found) en simulant que le service lève l'exception attendue.
          *   Tester les erreurs de sécurité (401 Unauthorized, 403 Forbidden) en faisant des appels sans token ou avec un token invalide.

## Suggestions de Projets pour Pratiquer

1.  **Atteindre une Couverture de Code de 80% (Intermédiaire)**
    *   **Description :** Intégrez le plugin Jacoco à votre projet Maven (`jacoco-maven-plugin`). Votre objectif est d'écrire suffisamment de tests unitaires et d'intégration pour que Jacoco rapporte une couverture de code d'au moins 80% pour vos couches de service et de contrôleur.
    *   **Piste Technique :** Concentrez-vous sur le test de toutes les branches conditionnelles (`if`/`else`) et de tous les cas d'erreur.

2.  **Tester la Sécurité (Avancé)**
    *   **Description :** Écrivez des tests d'intégration pour votre `SecurityConfig`.
    *   **Piste Technique :** Utilisez `@SpringBootTest` et `MockMvc`.
        1.  Écrivez un test qui appelle un endpoint protégé (ex: `POST /api/tasks`) sans token et qui vérifie que le statut est `401 Unauthorized`.
        2.  Écrivez un test qui s'authentifie, obtient un token, puis appelle le même endpoint avec le token dans le header `Authorization` et vérifie que le statut est `201 Created` (ou un autre code de succès). Pour cela, vous pouvez utiliser l'annotation `@WithMockUser` de Spring Security pour simuler un utilisateur authentifié.