# Module 2 : Créer un projet Spring Boot et ses fondations

Félicitations pour avoir terminé le premier module ! Nous avons maintenant le plan d'architecte de notre application. Il
est temps de nous rendre sur le chantier, de déballer les outils et de couler les fondations.

Vous pourriez vous demander : "Créer un projet de A à Z, ça ne va pas être incroyablement long et compliqué ?". C'est
une excellente question ! Il y a quelques années, la réponse aurait été "oui". Mais aujourd'hui, nous avons un outil
quasi magique : **Spring Initializr**.

Imaginez que pour construire une maison, vous pouviez recevoir un kit pré-assemblé avec les murs, les fenêtres, et toute
la plomberie déjà en place. Votre travail ne serait plus de tout fabriquer, mais d'assembler les pièces et de vous
concentrer sur l'aménagement intérieur. C'est exactement ce que Spring Boot et Spring Initializr font pour nous. Ils
gèrent toute la configuration complexe et fastidieuse pour que nous puissions nous concentrer sur ce qui compte
vraiment : le code de notre application.

Dans ce module, nous allons déballer ce "kit", le lancer pour la première fois et nous assurer que les fondations sont
solides avant de commencer à construire les murs.

## Objectifs Pédagogiques

À l'issue de ce module, vous serez capable de :

* **Générer** un projet Spring Boot fonctionnel avec les dépendances nécessaires en utilisant Spring Initializr.
* **Naviguer** et **expliquer** la structure d'un projet Maven.
* **Identifier** et **décrire** le rôle des annotations fondamentales comme `@SpringBootApplication`.
* **Configurer** et **lancer** l'application, puis la tester avec un premier endpoint simple.

## Notions Abordées et Compétences REAC

Ce module est notre première incursion dans le code et la structure d'un projet réel.

* **Spring Initializr :** L'outil web pour démarrer un projet Spring.
* **Maven :** L'outil de gestion de projet et de dépendances.
* **Structure d'un projet Spring Boot :** Organisation des fichiers et répertoires.
* **Annotations de base :** `@SpringBootApplication`, `@RestController`, `@GetMapping`.
* **Configuration externe :** Le fichier `application.properties`.

Ces notions sont le point de départ pratique pour la mise en œuvre des compétences du REAC :

* **CCP 1, 2 et 3 :** La création et la structuration du projet sont des étapes préalables et transverses à la
  conception de l'interface, de la persistance et de l'application multicouche. On pose ici le squelette qui accueillera
  le code de ces différentes compétences.

---

## 1. Spring Initializr : Votre Kit de Démarrage Personnalisé

Avant de pouvoir écrire du code, il nous faut une structure de projet. Mais quelles bibliothèques (dépendances)inclure ?
Comment les configurer pour qu'elles fonctionnent ensemble ?

C'est là que Spring Initializr entre en jeu. C'est un outil en ligne qui vous pose quelques questions simples et génère
pour vous un projet `.zip` complet, avec une structure standard et toutes les dépendances de base déjà configurées.

**Analogie :** Pensez à un configurateur de voiture en ligne. Vous ne construisez pas le moteur vous-même. Vous
choisissez simplement : "Je veux le moteur essence, la boîte automatique, et le pack multimédia". L'usine vous livre une
voiture prête à l'emploi. Ici, nous allons choisir "Je veux le pack Web, l'outil de développement Lombok, et la gestion
par Maven".

### Utilisation de Spring Initializr

Rendez-vous sur [start.spring.io](https://start.spring.io/).

Voici les options que nous allons choisir pour notre projet "Gestionnaire de Tâches" :

<procedure title="Configuration du projet sur Spring Initializr">
    <step>
        <b>Project</b> : Choisissez <b>Maven</b>. C'est notre gestionnaire de projet. Gradle est une alternative moderne, mais Maven reste un standard très répandu en entreprise.
    </step>
    <step>
        <b>Language</b> : <b>Java</b>.
    </step>
    <step>
        <b>Spring Boot</b> : Gardez la version stable par défaut (pas de SNAPSHOT ou M).
    </step>
    <step>
        <b>Project Metadata</b> :
        <ul>
            <li><b>Group</b> : <code>com.example</code> (souvent un nom de domaine inversé).</li>
            <li><b>Artifact</b> : <code>task-manager</code> (le nom de notre projet).</li>
            <li><b>Name</b> : <code>Do it now</code>.</li>
            <li><b>Description</b> : Un projet de gestionnaire de tâches.</li>
            <li><b>Package name</b> : <code>com.example.doitnow</code>.</li>
            <li><b>Packaging</b> : <b>Jar</b>. Cela signifie que notre application sera empaquetée dans un seul fichier <code>.jar</code> exécutable, avec un serveur web (Tomcat) intégré. C'est la méthode moderne et simple.</li>
            <li><b>Java</b> : Choisissez la version LTS (Long-Term Support) installée sur votre machine (ex: 17).</li>
        </ul>
    </step>
    <step>
        <b>Dependencies</b> : C'est la partie la plus importante ! Cliquez sur "ADD DEPENDENCIES..." et ajoutez :
        <ul>
            <li><b>Spring Web</b> : Essentiel pour créer des applications web et des API REST. Il inclut le serveur Tomcat.</li>
            <li><b>Lombok</b> : Une bibliothèque très pratique qui réduit le code "boilerplate" (répétitif) en générant automatiquement les getters, setters, constructeurs, etc.</li>
            <li><b>Spring Boot DevTools</b> : Des outils de développement qui permettent, entre autres, de redémarrer automatiquement l'application quand vous modifiez un fichier. Très pratique !</li>
        </ul>
    </step>
    <step>
        Cliquez sur le bouton <b>GENERATE</b>. Un fichier <code>task-manager.zip</code> est téléchargé. Décompressez-le et ouvrez-le avec votre IDE (IntelliJ, Eclipse, VS Code...).
    </step>
</procedure>

Vous venez de créer un projet Spring Boot complet et fonctionnel en quelques clics !

---

## 2. L'Arborescence du Projet : La Visite Guidée

En ouvrant le projet dans votre IDE, vous découvrirez une structure de fichiers bien définie. C'est une convention
Maven, ce qui signifie que presque tous les projets Java que vous rencontrerez auront une organisation similaire.

**Analogie :** C'est comme une cuisine professionnelle. Il y a le garde-manger (`resources`), la zone de préparation (
`java`), et le livre de recettes (`pom.xml`). Tout est à sa place, ce qui permet à n'importe quel cuisinier de s'y
retrouver rapidement.

```text
task-manager/
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── doitnow/
│   │   │               └── doItNowApplication.java  <-- Point d'entrée
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties                 <-- Configuration
│   └── test/
│       └── java/
│           └── com/ ...
├── .gitignore
└── pom.xml                                            <-- Recettes du projet
```

### Les Fichiers et Dossiers Clés

* `pom.xml` : Le cœur de notre projet Maven. Ce fichier XML (eXtensible Markup Language) décrit notre projet : son nom,
  sa version, et surtout, la liste de ses **dépendances** (les "ingrédients" comme Spring Web). Quand Maven construit le
  projet, il lit ce fichier et télécharge automatiquement toutes les bibliothèques nécessaires.
* `src/main/java` : C'est ici que vit tout notre code source Java.
* `doItNowApplication.java` : Le fichier de démarrage. C'est lui qui contient la méthode `main` pour lancer toute
  l'application.
* `src/main/resources` : Le "garde-manger". Il contient les fichiers de configuration, les fichiers statiques (images,
  CSS...), etc.
* `application.properties` : Le fichier de configuration principal de notre application. On y mettra l'adresse de la
  base de données, le port du serveur, etc.
* `src/test/java` : Le répertoire dédié aux tests unitaires et d'intégration.

### Exercice 1 : Explorer le `pom.xml`

Ouvrez le fichier `pom.xml`. Repérez la section `<dependencies>`. Pouvez-vous identifier les trois dépendances que nous
avons ajoutées via Spring Initializr ?

#### Correction exercice 1 {collapsible='true'}

En regardant dans la balise `<dependencies>`, vous devriez trouver trois blocs `<dependency>` qui ressemblent à ceci :

```xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
<groupId>org.projectlombok</groupId>
<artifactId>lombok</artifactId>
<optional>true</optional>
</dependency>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-devtools</artifactId>
<scope>runtime</scope>
<optional>true</optional>
</dependency>
```

* `spring-boot-starter-web` correspond à "Spring Web".
* `lombok` correspond à "Lombok".
* `spring-boot-starter-devtools` correspond à "Spring Boot DevTools".

### Vulnérabilité sur Jackson

La version 4.0.3 de Spring Boot embarque la dépendance Jackson 3.0.4. Cette version possède deux vulnérabilités 
`CVE-2026-29062` et `GHSA-72hv-8253-57qq` qui sont toutes deux corrigés dans la version 3.1.0 de Jackson.
Il faut donc surcharger la version de Jackson dans Spring Boot.

D'abord dans `properties` ajoutez la version de Jackson :
```
<properties>
        <java.version>17</java.version>
        <jackson.version>3.1.0</jackson.version>
</properties>
```

Ensuite, ajoutez une balise `dependencyManagement` au même niveau que `properties` :

```xml
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>tools.jackson</groupId>
                <artifactId>jackson-bom</artifactId>
                <version>${jackson.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
```

#### Dependency Management avec Maven

---

##### 1. Le problème de départ

Dans votre projet, vous utilisez **Spring Boot**.

Spring Boot fournit ce que l’on appelle un **BOM** (*Bill Of Materials*), c’est-à-dire :
une liste centralisée de versions de dépendances compatibles entre elles.

Concrètement :
- vous ne précisez pas les versions
- Spring Boot les choisit pour vous

**Exemple**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

Ici, aucune version n’est indiquée, car elle est gérée automatiquement.

##### 2. Le problème rencontré (sécurité)

Spring Boot 4.0.3 utilise `jackson-core:3.0.4`

Or cette version contient une vulnérabilité.

Donc votre projet est vulnérable même si vous n’avez jamais ajouté Jackson directement

**C’est ce qu’on appelle une dépendance transitive.**

##### 3. Rôle de `<dependencyManagement>`

Le bloc `<dependencyManagement>`

Sert à définir des versions de dépendances sans les ajouter directement au projet

Très important :

**cela ne rajoute aucune dépendance**

Cela impose des versions quand elles sont utilisées ailleurs.

Donc ici on dit à Spring Boot : "Toutes les dépendances Jackson doivent utiliser la version 3.1.0"

Spring Boot nous sert un menu complet, mais les ingrédients Jackson sont avariés, le BOM (Bill Of Material) nous 
permet de les remplacer par des ingrédients plus sains. 

Sans cela, il faudrait lister tous les composants de Jackson 
et les importer dans la bonne version sans en oublier un seul au risque de créer des incohérences.

---

## 3. Les Annotations Fondamentales : La Magie de Spring

Ouvrez maintenant le fichier `doItNowApplication.java`. Le code est très court !

```java
package com.example.doitnow;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class doitnowApplication {

    public static void main(String[] args) {
        SpringApplication.run(doitnowApplication.class, args);
    }
}
```

La ligne la plus importante ici est `@SpringBootApplication`.

**Analogie :** Une annotation en Java, c'est comme une étiquette ou un post-it que vous collez sur un élément de votre
code (une classe, une méthode...). Quand Spring démarre, il scanne tout le code à la recherche de ces post-its et
effectue des actions spéciales en fonction de ce qu'il lit. `@SpringBootApplication` est le post-it principal qui
dit : "C'est ici que tout commence !".

Cette annotation est en réalité un raccourci pour trois autres annotations très puissantes :

```plantuml
@startuml
!theme plain
skinparam rectangle {
    shadowing false
    borderRadius 10
    stereotypeFontSize 12
}

rectangle "@SpringBootApplication" as SBA <<Annotation>> {
  rectangle "@EnableAutoConfiguration" as EnaAuto <<Annotation>>
  rectangle "@ComponentScan" as CompScan <<Annotation>>
  rectangle "@Configuration" as Config <<Annotation>>
}

note right of EnaAuto : Active la configuration\nautomatique de Spring Boot.
note right of CompScan : Scanne le package actuel\net ses sous-packages à la\nrecherche de composants Spring.
note right of Config : Permet d'enregistrer des\nbeans supplémentaires dans la classe.

@enduml
```

* `@EnableAutoConfiguration` : C'est la magie principale de Spring Boot. Il regarde les dépendances que vous avez
  ajoutées (comme `spring-boot-starter-web`) et essaie de configurer automatiquement tout ce dont vous avez besoin. Vous
  avez ajouté le starter web ? Il configure un serveur Tomcat pour vous.
* `@ComponentScan` : Il demande à Spring de scanner tous les fichiers dans le package actuel (`com.example.doitnow`)
  et ses sous-packages, à la recherche d'autres annotations spéciales (`@Component`, `@Service`, `@RestController`...)
  pour les gérer automatiquement.
* `@Configuration` : Indique que cette classe peut contenir des définitions de configuration.

Vous n'avez pas besoin de retenir chaque détail, mais comprenez l'idée : **une seule annotation déclenche une cascade de
configurations intelligentes et automatiques.**

---

## 4. Configuration et Premier Lancement

Notre application est presque prête à être lancée. Faisons une petite modification pour voir comment fonctionne la
configuration et créons un premier "endpoint" pour vérifier que tout fonctionne.

### a. Modifier la configuration

Le fichier `application.properties` est actuellement vide. C'est ici que nous pouvons surcharger la configuration par
défaut de Spring Boot. Par défaut, le serveur web démarre sur le port `8080`. Changeons-le.

Ajoutez cette ligne dans `src/main/resources/application.properties` :

```properties
server.port=8081
```

### b. Créer un premier Controller

Pour que notre application puisse répondre à une requête web, nous devons créer un **Controller**. Suivant notre
architecture en couches, le Controller est la porte d'entrée HTTP.

<procedure title="Création du premier Controller">
    <step>
        Créez un nouveau package `controller` à l'intérieur de `com.example.doitnow`.
    </step>

<step>
        Dans ce package, créez une nouvelle classe Java nommée `HealthController`.
</step>

<step>
        Copiez-y le code suivant :
        
```java
        package com.example.doitnow.controller;

        import org.springframework.web.bind.annotation.GetMapping;
        import org.springframework.web.bind.annotation.RestController;

        import java.util.Map;
        import java.util.HashMap;

        // @RestController indique à Spring que cette classe est un contrôleur
        // et que les réponses de ses méthodes doivent être en JSON.
        @RestController
        public class HealthController {

            // @GetMapping mappe les requêtes HTTP GET sur "/api/health"
            // à cette méthode.
            @GetMapping("/api/health")
            public Map<String, String> checkHealth() {
                // Crée une simple map pour la réponse JSON
                Map<String, String> response = new HashMap<>();
                response.put("status", "UP");
                return response; // Spring la convertira en {"status": "UP"}
            }
        }
```
</step>

</procedure>

**Explication des annotations :**

* `@RestController` : C'est la combinaison de `@Controller` (qui déclare la classe comme un bean de contrôleur) et
  `@ResponseBody` (qui dit que la valeur de retour de chaque méthode doit être écrite directement dans le corps de la
  réponse, généralement en JSON).
* `@GetMapping("/api/health")` : Indique que toute requête HTTP `GET` vers l'URL `/api/health` doit être gérée par cette
  méthode.

```plantuml
@startuml
class HealthController {
  + checkHealth(): Map<String, String>
}
note top of HealthController
  @RestController
end note
note left of HealthController::checkHealth
  @GetMapping("/api/health")
end note
@enduml
```

### c. Lancer l'application

Vous pouvez maintenant lancer votre application. Dans votre IDE, trouvez le fichier `doitnowApplication.java`,
faites un clic droit dessus et choisissez "Run".

Vous devriez voir le logo de Spring Boot apparaître dans la console, suivi de nombreuses lignes de log. L'une des
dernières lignes devrait ressembler à :
`Tomcat started on port(s): 8081 (http)`

Ouvrez votre navigateur web ou un client API comme Postman et allez à l'adresse `http://localhost:8081/api/health`.

Vous devriez voir s'afficher :

```json
{
  "status": "UP"
}
```

**Félicitations ! Vous avez créé, configuré, et lancé votre première application Spring Boot !**

---

## TP 2 : Création et Lancement du Projet Fil Rouge

Ce TP consiste à réaliser toutes les étapes que nous venons de voir pour initialiser notre projet "Gestionnaire de
Tâches".

### Étape 1 : Générer le projet

Utilisez Spring Initializr ([start.spring.io](https://start.spring.io/)) avec les métadonnées et dépendances exactes que
nous avons vues dans ce module. Téléchargez et décompressez le projet.

### Étape 2 : Importer et explorer

Ouvrez le projet dans votre IDE préféré (IntelliJ est recommandé pour son excellente intégration avec Spring). Prenez
une minute pour vous familiariser avec l'arborescence des fichiers.

### Étape 3 : Configurer et lancer

1. Modifiez le fichier `application.properties` pour que l'application se lance sur le port `9000`.
2. Lancez l'application via la classe `doitnowApplication`. Vérifiez dans la console que le port `9000` est bien
   utilisé.

### Étape 4 : Créer un endpoint de bienvenue

1. Créez un package `controller`.
2. À l'intérieur, créez une classe `WelcomeController`.
3. Dans cette classe, créez une méthode qui répond aux requêtes `GET` sur l'URL `/api/welcome` et qui retourne une
   simple chaîne de caractères : `"Bienvenue sur l'API du Gestionnaire de Tâches !"`.
4. Relancez l'application (si vous avez DevTools, elle devrait se relancer toute seule après la sauvegarde). Testez
   l'endpoint `http://localhost:9000/api/welcome` dans votre navigateur.

### Correction TP 2 {collapsible='true'}

#### Étape 1 & 2

Ces étapes consistent à suivre les instructions du début du module. Le résultat est un projet Spring Boot importé dans
l'IDE.

#### Étape 3 : Fichier `application.properties`

Le contenu du fichier `src/main/resources/application.properties` doit être :

```properties
server.port=9000
```

En lançant l'application, la console doit afficher : `Tomcat started on port(s): 9000 (http)`

#### Étape 4 : Classe `WelcomeController`

Le fichier `src/main/java/com/example/doitnow/controller/WelcomeController.java` doit contenir :

```java
package com.example.doitnow.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class WelcomeController {

    @GetMapping("/api/welcome")
    public String getWelcomeMessage() {
        return "Bienvenue sur l'API du Gestionnaire de Tâches !";
    }
}
```

En accédant à `http://localhost:9000/api/welcome`, le navigateur doit afficher le message de bienvenue.

---

## Auto-évaluation

<tabs>
<tab title="Questions">

<h4>Questions ouvertes</h4>

1.  Quel est le rôle du fichier `pom.xml` dans un projet Maven ?
2.  Expliquez ce que fait l'annotation `@SpringBootApplication` et les trois annotations qui la composent.
3.  Quelle est la différence entre `@Controller` et `@RestController` ?

<h4>Questions à choix multiple</h4>

4. Où se trouve le fichier principal pour configurer le port du serveur de votre application Spring Boot ?

* a) `pom.xml`
* b) Dans la classe `main`
* c) `src/main/resources/application.properties`
* d) `src/main/java/config/ServerConfig.java`

5. Quelle dépendance Maven est indispensable pour créer des endpoints REST ?

* a) `spring-boot-starter-data-jpa`
* b) `spring-boot-starter-web`
* c) `spring-boot-starter-security`
* d) `lombok`

</tab>
<tab title="Corrections">
<h3>Réponses aux questions ouvertes</h3>
<ol>
<li>
Le fichier <code>pom.xml</code> (Project Object Model) est le fichier de configuration central d'un projet Maven. Ses rôles principaux sont de décrire le projet (nom, version...), de gérer ses dépendances (les bibliothèques externes nécessaires) et de définir comment le projet doit être construit (compilé, testé, empaqueté...).
</li>
<li>
L'annotation <code>@SpringBootApplication</code> est une annotation de commodité qui marque la classe principale d'une application Spring Boot. Elle combine trois autres annotations :
<ul>
<li>
<strong>@EnableAutoConfiguration</strong> : active le mécanisme de configuration automatique de Spring Boot.
</li>
<li>
<strong>@ComponentScan</strong> : demande à Spring de scanner le package courant et ses sous-packages à la recherche de composants (comme les contrôleurs, services, etc.).
</li>
<li>
<strong>@Configuration</strong> : permet à la classe d'être une source de définitions de beans.
</li>
</ul>
</li>
<li>
<code>@Controller</code> est une annotation générique qui marque une classe comme un contrôleur Spring. Elle est souvent utilisée dans les applications web traditionnelles où les méthodes retournent des noms de vues (ex: une page HTML). <code>@RestController</code> est une annotation spécialisée pour les API REST. C'est une combinaison de <code>@Controller</code> et <code>@ResponseBody</code>. Elle indique que toutes les méthodes de la classe retourneront des données (ex: JSON) directement dans le corps de la réponse HTTP, plutôt que de résoudre une vue.
</li>
</ol>
<h3>Réponses aux QCM</h3>
<ol start="4">
<li>
<p>
c) <code>src/main/resources/application.properties</code>
</p>
</li>
<li>
<p>
b) <code>spring-boot-starter-web</code>
</p>
</li>
</ol>
</tab>
</tabs>

---

## Conclusion

Excellent travail ! Dans ce module, nous sommes passés du plan à la réalité. Vous avez appris à utiliser Spring
Initializr pour créer un projet robuste en quelques secondes, à comprendre sa structure, et à le lancer. Vous avez même
créé votre premier endpoint et vu votre application répondre dans le navigateur.

Ce n'est peut-être qu'un simple message de "bienvenue", mais c'est une étape cruciale. Nous avons maintenant une base
saine et fonctionnelle sur laquelle nous allons pouvoir construire toute la logique de notre application.

Dans le prochain module, nous allons nous appuyer sur ces fondations pour implémenter notre architecture en 3 couches et
créer les véritables endpoints CRUD pour gérer nos tâches. La construction commence vraiment maintenant !

## Questions Techniques pour l'Examen CDA

1. **Qu'est-ce que Spring Boot et quel est son avantage principal par rapport à Spring Framework classique ?**
   > Spring Boot est une surcouche du framework Spring qui simplifie radicalement la création d'applications Spring. Son
   avantage principal est "l'autoconfiguration". Il analyse le classpath et les propriétés pour configurer
   automatiquement l'application avec des réglages par défaut sensés, réduisant ainsi massivement le code de
   configuration manuel. Il promeut également une approche "opinionated" (avec des avis tranchés) sur la manière de
   construire des applications, ce qui accélère le développement.

2. **Qu'est-ce qu'un "starter" dans Spring Boot ? Citez-en un.**
   > Un starter est un ensemble de descripteurs de dépendances pratiques que l'on peut inclure dans son application. Il
   regroupe toutes les dépendances communes et transitives pour une fonctionnalité spécifique, ce qui évite d'avoir à
   gérer manuellement des dizaines de bibliothèques. Un exemple courant est `spring-boot-starter-web` qui inclut tout le
   nécessaire pour créer une application web (Spring MVC, Tomcat, Jackson pour le JSON, etc.).

3. **À quoi sert la dépendance `spring-boot-devtools` ?**
   > Elle fournit des outils pour améliorer l'expérience de développement. Sa fonctionnalité la plus connue est le
   redémarrage automatique ("live reload") de l'application lorsqu'un fichier du classpath est modifié. Cela accélère
   considérablement le cycle de développement car on n'a pas besoin de relancer manuellement l'application après chaque
   changement de code.

4. **Quelle est la différence entre un packaging `Jar` et `War` dans un projet Spring Boot ?**
   > * **Jar** : Produit un fichier `.jar` exécutable autonome. Il embarque le serveur d'application (comme Tomcat) à
       l'intérieur du fichier. C'est l'approche privilégiée par Spring Boot, car elle permet de lancer l'application
       avec une simple commande `java -jar mon-app.jar`.
   > * **War** : Produit un fichier `.war` (Web Application Archive) qui doit être déployé sur un serveur d'application
       externe (comme une instance Tomcat ou JBoss séparée). C'est l'approche plus traditionnelle des applications Java
       EE.

5. **Où Spring Boot cherche-t-il les composants (comme les controllers) par défaut ?**
   > Grâce à l'annotation `@ComponentScan` (incluse dans `@SpringBootApplication`), Spring Boot scanne par défaut le
   package de la classe annotée avec `@SpringBootApplication` ainsi que tous ses sous-packages. C'est pour cela qu'il
   est crucial de placer la classe principale à la racine de notre package de base (ex: `com.example.doitnow`).

## Suggestions de Projets pour Pratiquer

1. **API "Générateur de Nombre Aléatoire" (Débutant)**

* **Description :** Créez un projet Spring Boot qui expose un seul endpoint.
* **Piste Technique :** Créez un endpoint `GET /api/random` qui retourne un objet JSON contenant un nombre aléatoire.
  Exemple de réponse : `{ "value": 42 }`. Cela vous fera pratiquer la création de projet, la mise en place d'un
  contrôleur et le retour de JSON.

2. **API "Informations Système" (Débutant)**

* **Description :** Créez une API qui donne des informations de base sur le système où elle tourne.
* **Piste Technique :** Créez un endpoint `GET /api/info`. Dans la méthode du contrôleur, utilisez
  `System.getProperty("java.version")` et `System.getProperty("os.name")` pour récupérer la version de Java et le nom du
  système d'exploitation. Retournez ces informations dans un JSON.