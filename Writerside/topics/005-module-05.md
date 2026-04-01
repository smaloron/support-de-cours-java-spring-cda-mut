# Module 5 : Sécurisation de l'API avec Spring Security et JWT

Jusqu'à présent, notre API est robuste, bien structurée, mais elle est complètement ouverte. C'est comme une maison
solide avec de belles pièces, mais sans porte d'entrée ni serrures. N'importe qui peut entrer, voir les tâches de tout
le monde, en ajouter, en supprimer... C'est un problème majeur !

Il est temps d'installer un système de sécurité de pointe. Nous allons mettre en place deux mécanismes fondamentaux :

1. **L'Authentification :** Qui êtes-vous ? C'est le processus de vérification de l'identité d'un utilisateur. C'est
   comme présenter sa carte d'identité pour prouver qu'on est bien la personne qu'on prétend être.
2. **L'Autorisation :** Qu'avez-vous le droit de faire ? Une fois authentifié, on vérifie si l'utilisateur a les
   permissions nécessaires pour effectuer une action. Ce n'est pas parce que vous êtes entré dans l'immeuble que vous
   avez le droit d'entrer dans tous les appartements.

Pour une API REST "stateless", la méthode moderne pour gérer cela est l'utilisation des **JSON Web Tokens (JWT)**. C'est
un peu comme un badge de conférence : une fois que vous vous êtes enregistré (authentifié), on vous donne un badge (le
JWT) que vous devez présenter à l'entrée de chaque salle (chaque requête API). Ce badge contient votre identité et vos
droits, et il est infalsifiable.

Ce module peut sembler complexe, mais Spring Security, bien que très puissant, rend sa mise en place beaucoup plus
simple qu'il n'y paraît.

## Objectifs Pédagogiques

À l'issue de ce module, vous serez capable de :

* **Comprendre** la différence entre authentification et autorisation.
* **Expliquer** le fonctionnement d'un flux d'authentification stateless avec JWT.
* **Configurer** Spring Security pour protéger les endpoints de votre application.
* **Implémenter** des endpoints publics pour l'inscription (`/register`) et la connexion (`/login`).
* **Générer et valider** des tokens JWT pour sécuriser les requêtes.

## Notions Abordées et Compétences REAC

Ce module aborde des compétences de sécurité logicielle qui sont hautement valorisées sur le marché du travail.

* **Spring Security :** Le framework de sécurité de référence dans l'écosystème Spring.
* **Authentification vs. Autorisation :** Concepts fondamentaux de la sécurité.
* **Flux JWT :** Inscription, connexion, génération de token, validation de token.
* **`SecurityFilterChain` :** La configuration centrale de la sécurité HTTP.
* **`PasswordEncoder` :** Hachage sécurisé des mots de passe (BCrypt).
* **`UserDetailsService` :** Le contrat pour charger les données d'un utilisateur.
* **Filtres de sécurité :** Intercepter et traiter les requêtes avant qu'elles n'atteignent le contrôleur.

Ces notions sont directement liées à des compétences critiques du REAC :

* **CCP 3 - Concevoir et développer une application multicouche répartie :** La sécurisation des points d'accès de l'
  application est une composante non négociable de cette compétence. Une application qui n'est pas sécurisée n'est pas
  complète.

---

## 1. Concepts : JWT et le Flux d'Authentification Stateless

Dans une application web traditionnelle (avec état, "stateful"), le serveur crée une session après la connexion et
envoie un cookie au navigateur. À chaque requête, le navigateur renvoie ce cookie, et le serveur retrouve la session
correspondante.

Mais notre API est **stateless** ! Le serveur ne stocke rien. Comment faire ? Avec les JWT.

### Qu'est-ce qu'un JWT ?

Un JWT est une chaîne de caractères longue et cryptique, composée de 3 parties séparées par des points :
`Header.Payload.Signature`.

**Analogie :** C'est une carte d'identité numérique.

* **Header (En-tête) :** Le type de carte et l'algorithme de signature utilisé.
* **Payload (Charge utile) :** Les informations sur le porteur de la carte (nom, email, rôles...). Ce sont les "claims".
  **Attention : ces informations sont encodées, pas chiffrées !** N'importe qui peut les lire. N'y mettez jamais de
  données sensibles.
* **Signature :** C'est la partie la plus importante. Elle est créée en combinant le Header, le Payload et une **clé
  secrète** que seul le serveur connaît. C'est ce qui garantit que le token n'a pas été modifié. Si quelqu'un essaie de
  changer son nom dans le Payload, la signature ne correspondra plus.

### Anatomie détaillée d'un JWT

Pour bien comprendre, prenons un exemple concret. Un JWT ressemble à ceci :

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyQGVtYWlsLmNvbSIsImlhdCI6MTcxNjQ5OTIwMCwiZXhwIjoxNzE2NTg1NjAwfQ.abc123signature
```

Chaque partie, une fois décodée en Base64, donne du JSON lisible :

**1. Header** (avant le premier point) :
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
→ Indique que le token est signé avec l'algorithme HMAC-SHA256.

**2. Payload** (entre les deux points) :
```json
{
  "sub": "user@email.com",
  "iat": 1716499200,
  "exp": 1716585600
}
```
→ `sub` (subject) : l'identité de l'utilisateur.
→ `iat` (issued at) : la date de création du token (timestamp UNIX).
→ `exp` (expiration) : la date d'expiration du token.

> **Point clé pédagogique :** Ces "claims" sont simplement encodées en Base64, pas chiffrées. Vous pouvez aller sur [jwt.io](https://jwt.io) et coller n'importe quel JWT pour voir son contenu. C'est pourquoi on ne met **jamais** de données sensibles (mot de passe, numéro de carte bancaire) dans un JWT.

**3. Signature** (après le dernier point) :
```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  votre_clé_secrète
)
```
→ Le serveur recalcule cette signature à chaque requête. Si elle ne correspond pas, le token a été falsifié et la requête est rejetée.

### Le flux d'authentification

```plantuml
@startuml
title Flux d'Authentification avec JWT

actor Client
participant "Serveur d'Authentification" as AuthServer
participant "API Sécurisée" as ApiServer

Client -> AuthServer: 1. POST /api/auth/login\n(email, mot de passe)
activate AuthServer
AuthServer -> AuthServer: 2. Vérifie les identifiants
AuthServer -> AuthServer: 3. Génère un JWT signé
AuthServer --> Client: 4. Retourne le JWT
deactivate AuthServer

Client -> ApiServer: 5. GET /api/tasks\nHeader: Authorization: Bearer <JWT>
activate ApiServer
ApiServer -> ApiServer: 6. Valide la signature du JWT\n(avec la clé secrète)
ApiServer -> ApiServer: 7. Extrait l'identité de l'utilisateur
ApiServer --> Client: 8. Retourne les données protégées
deactivate ApiServer

@enduml
```

1. L'utilisateur envoie ses identifiants (email/mot de passe) à un endpoint public (`/login`).
2. Le serveur vérifie les identifiants.
3. Si c'est correct, il génère un JWT qui contient l'identité de l'utilisateur (ex: son email).
4. Le serveur renvoie ce JWT au client.
5. Le client stocke ce JWT (ex: dans le `localStorage` du navigateur). Pour **toutes** les requêtes suivantes vers des
   endpoints protégés, le client doit inclure le JWT dans le header `Authorization`, sous la forme `Bearer <token>`.
6. À chaque requête, le serveur regarde ce header, vérifie la signature du JWT pour s'assurer qu'il est valide et non
   falsifié.
7. Si le token est valide, le serveur sait qui fait la requête et peut traiter la demande.

---

## 2. Mise en Place de Spring Security

### 2.1 Comprendre l'architecture de Spring Security

Avant de plonger dans le code, il est essentiel de comprendre **comment Spring Security fonctionne en interne**. Cela vous évitera de copier du code sans comprendre ce qui se passe.

**Le principe de la chaîne de filtres (Filter Chain) :**

Spring Security repose sur le pattern **Intercepting Filter**. Quand une requête HTTP arrive, elle ne va pas directement au contrôleur. Elle traverse d'abord une série de filtres, chacun ayant un rôle spécifique :

```
Requête HTTP
    ↓
[Filtre CORS]
    ↓
[Filtre CSRF]
    ↓
[Notre filtre JWT] ← c'est ici qu'on intervient
    ↓
[Filtre d'authentification]
    ↓
[Filtre d'autorisation]
    ↓
Contrôleur (@RestController)
```

Chaque filtre peut décider de :
- **Laisser passer** la requête au filtre suivant (`filterChain.doFilter(request, response)`)
- **Bloquer** la requête en renvoyant une erreur (401, 403...)
- **Enrichir** la requête avec des informations (comme l'identité de l'utilisateur)

Notre filtre JWT personnalisé fait exactement ça : il intercepte la requête, vérifie le token, et si tout est valide, il informe Spring Security de l'identité de l'utilisateur via le `SecurityContextHolder`.

### 2.2 Le SecurityContextHolder : le cœur du système

Le `SecurityContextHolder` est l'objet le plus important de Spring Security. C'est un conteneur **thread-local** (chaque requête HTTP a son propre thread et donc son propre contexte) qui stocke les informations de l'utilisateur authentifié.

```
SecurityContextHolder
    └── SecurityContext
            └── Authentication
                    ├── Principal (UserDetails → l'identité)
                    ├── Credentials (le mot de passe, souvent effacé après auth)
                    └── Authorities (les rôles/permissions)
```

> **Pourquoi c'est important ?** Quand notre filtre JWT valide un token, il crée un objet `Authentication` et le place dans le `SecurityContextHolder`. Tous les filtres suivants, et même votre code métier, peuvent alors consulter `SecurityContextHolder.getContext().getAuthentication()` pour savoir qui est l'utilisateur courant.

### 2.3 Configuration initiale

**Étape 1 : Ajouter les dépendances**

Ajoutez ces dépendances à votre `pom.xml` :

```xml
<!-- Spring Security : le framework de sécurité -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

        <!-- JWT library (3 modules nécessaires) -->
        <!-- jjwt-api : les interfaces et classes publiques -->
<dependency>
<groupId>io.jsonwebtoken</groupId>
<artifactId>jjwt-api</artifactId>
<version>0.11.5</version>
</dependency>
        <!-- jjwt-impl : l'implémentation (runtime seulement) -->
<dependency>
<groupId>io.jsonwebtoken</groupId>
<artifactId>jjwt-impl</artifactId>
<version>0.11.5</version>
<scope>runtime</scope>
</dependency>
        <!-- jjwt-jackson : sérialisation JSON avec Jackson (runtime seulement) -->
<dependency>
<groupId>io.jsonwebtoken</groupId>
<artifactId>jjwt-jackson</artifactId>
<version>0.11.5</version>
<scope>runtime</scope>
</dependency>
```

> **Point pédagogique – Pourquoi 3 dépendances jjwt ?**
> La librairie JJWT suit le principe de séparation API/Implémentation. Votre code compile contre `jjwt-api` (les interfaces), et à l'exécution, `jjwt-impl` fournit l'implémentation concrète. `jjwt-jackson` est le "pont" pour que JJWT puisse convertir les claims en JSON via Jackson (déjà présent dans Spring Boot). Ce pattern de conception est fréquent en Java (pensez à SLF4J/Logback).

> **Attention :** Dès que vous ajoutez `spring-boot-starter-security` et relancez votre application, **tous vos endpoints seront protégés par défaut** ! Spring Boot génère un mot de passe aléatoire visible dans la console. C'est le comportement par défaut qu'on va remplacer par notre configuration JWT.

**Étape 2 : Créer l'entité `User`**

```java
// Dans model/User.java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class User implements UserDetails {
    private String id;
    private String email;
    private String password;

    // --- Implémentation de UserDetails ---
    // Spring Security utilise cette interface pour connaître
    // l'identité et les droits de l'utilisateur.

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        // Pour l'instant, pas de rôles. On retourne une liste vide.
        return List.of();
    }

    @Override
    public String getUsername() {
        // Spring Security utilise "username". Dans notre cas, c'est l'email.
        return email;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true; // Le compte n'expire pas
    }

    @Override
    public boolean isAccountNonLocked() {
        return true; // Le compte n'est pas verrouillé
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true; // Les identifiants n'expirent pas
    }

    @Override
    public boolean isEnabled() {
        return true; // Le compte est activé
    }
}
```

> **Pourquoi implémenter `UserDetails` ?**
> C'est le **contrat** entre votre modèle utilisateur et Spring Security. Sans cette interface, Spring Security ne sait pas comment récupérer le nom d'utilisateur, le mot de passe ou les droits. Les méthodes `isAccountNonExpired()`, `isAccountNonLocked()`, etc. permettent de gérer des scénarios avancés (compte banni, expiré...). Pour l'instant, on retourne `true` partout pour simplifier.

> **Pourquoi `@Builder` ?**
> Le pattern Builder (fourni par Lombok) permet de construire un objet User de manière fluide et lisible :
> `User.builder().email("john@test.com").password(encoded).build()`. C'est beaucoup plus clair qu'un constructeur avec 5 paramètres.

**Étape 3 : Configurer le `PasswordEncoder`**

On ne stocke **JAMAIS** les mots de passe en clair ! On stocke leur "hash". BCrypt est l'algorithme standard pour cela.

```java
// Dans config/ApplicationConfig.java
@Configuration
@RequiredArgsConstructor
public class ApplicationConfig {

    private final InMemoryUserRepository userRepository;

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

> **Comprendre le hachage avec BCrypt :**
>
> Quand un utilisateur s'inscrit avec le mot de passe `"MonMotDePasse123"`, BCrypt le transforme en quelque chose comme :
> `$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy`
>
> Ce hash contient 3 informations : l'algorithme (`$2a$`), le "coût" de calcul (`$10$`), et le salt + le hash lui-même. Le **salt** est une valeur aléatoire unique, générée automatiquement, qui fait que deux utilisateurs avec le même mot de passe auront des hash **différents**. Cela empêche les attaques par "rainbow table" (tables précalculées de hash).
>
> Pour vérifier un mot de passe lors du login, BCrypt recalcule le hash avec le même salt et compare les résultats. L'opération inverse (retrouver le mot de passe à partir du hash) est **mathématiquement impossible**.

L'annotation `@Bean` indique à Spring de créer un objet de ce type et de le mettre à sa disposition pour l'injection de dépendances.

---

## 3. Configuration de la Sécurité HTTP

C'est ici que nous allons dire à Spring Security :

* Quels endpoints sont publics (comme `/login`).
* Quels endpoints sont protégés.
* Comment gérer les sessions (on veut les désactiver).
* Quel filtre de sécurité utiliser pour valider les JWT.

Nous faisons cela en définissant un bean de type `SecurityFilterChain`.

```java
// Dans config/SecurityConfig.java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .csrf(AbstractHttpConfigurer::disable) // Désactiver CSRF car on utilise JWT
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/**").permitAll() // Endpoints publics
                        .anyRequest().authenticated() // Toutes les autres requêtes nécessitent une authentification
                )
                .sessionManagement(sess -> sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS)); // Pas de session

        // On ajoutera notre filtre JWT ici plus tard

        return http.build();
    }
}
```

### Explication détaillée de chaque ligne

* **`@EnableWebSecurity`** : Active la configuration personnalisée de Spring Security. Sans cette annotation, Spring utilise la configuration par défaut (formulaire de login, protection basique).

* **`csrf(AbstractHttpConfigurer::disable)`** : La protection CSRF (Cross-Site Request Forgery) est utile pour les applications web stateful basées sur des sessions/cookies. Dans notre cas, le JWT n'est pas envoyé automatiquement comme un cookie : le client doit l'ajouter manuellement à chaque requête dans le header `Authorization`. Les attaques CSRF classiques deviennent donc impossibles.

* **`authorizeHttpRequests`** : Définit les règles d'accès. Le pattern `/api/auth/**` signifie "toute URL commençant par /api/auth/", donc `/api/auth/register` et `/api/auth/login` seront accessibles sans authentification.

* **`sessionManagement(STATELESS)`** : La configuration la plus importante ! On dit à Spring de ne **jamais** créer de session HTTP. Chaque requête est indépendante et doit contenir son propre token d'authentification. C'est le fondement d'une architecture REST stateless.

> **Piège courant :** Si vous oubliez `SessionCreationPolicy.STATELESS`, Spring créera une session après la première authentification réussie. Votre API "fonctionnera" lors des tests, mais vous aurez en réalité une authentification par session, pas par JWT. Le bug sera subtil et difficile à diagnostiquer.

---

## 4. Implémentation du Flux d'Authentification

Nous avons besoin de plusieurs pièces qui s'assemblent comme un puzzle. Voici une vue d'ensemble de ce que fait chaque composant et comment ils interagissent :

```
[Client] → requête HTTP → [JwtAuthenticationFilter]
                                   ↓
                          Extrait le token du header
                                   ↓
                          [JwtService].extractUsername(token)
                                   ↓
                          [UserDetailsService].loadUserByUsername(email)
                                   ↓
                          [JwtService].isTokenValid(token, userDetails)
                                   ↓
                          Met à jour SecurityContextHolder
                                   ↓
                          [Contrôleur] traite la requête
```

```mermaid
sequenceDiagram
    participant Client
    participant Filter as JwtAuthenticationFilter
    participant JwtService
    participant UDS as UserDetailsService
    participant Context as SecurityContextHolder
    participant Controller as Contrôleur

    Client->>Filter: Requête HTTP avec Header Authorization
    Filter->>Filter: Extrait le token du header "Bearer <token>"
    Filter->>JwtService: extractUsername(token)
    JwtService-->>Filter: userEmail
    Filter->>UDS: loadUserByUsername(email)
    UDS-->>Filter: UserDetails
    Filter->>JwtService: isTokenValid(token, userDetails)
    JwtService-->>Filter: true / false
    alt Token valide
        Filter->>Context: setAuthentication(authToken)
        Filter->>Controller: doFilter(request, response)
        Controller-->>Client: 200 OK — Données protégées
    else Token invalide ou absent
        Filter-->>Client: 401 Unauthorized
    end
```

### 4.1 Les DTOs d'authentification

Avant de créer les services, définissons les objets qui vont transporter les données entre le client et le serveur.

> **Rappel sur les DTOs (Data Transfer Objects) :** Ce sont des classes simples dont le seul but est de structurer les données échangées via l'API. Ils permettent de ne pas exposer directement les entités du modèle (comme `User` avec son mot de passe hashé) et de ne transporter que les données nécessaires.

```java
// Dans dto/auth/RegisterRequest.java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class RegisterRequest {
    private String email;
    private String password;
}
```

```java
// Dans dto/auth/AuthenticationRequest.java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AuthenticationRequest {
    private String email;
    private String password;
}
```

```java
// Dans dto/auth/AuthenticationResponse.java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AuthenticationResponse {
    private String token;
}
```

> **Pourquoi `RegisterRequest` et `AuthenticationRequest` sont-ils identiques ?** Pour l'instant, oui. Mais en pratique, `RegisterRequest` pourrait contenir des champs supplémentaires (nom, prénom, confirmation du mot de passe...). Séparer les DTOs dès le départ respecte le **Single Responsibility Principle** et facilite l'évolution future.

### 4.2 Le Repository utilisateur (stockage en mémoire)

```java
// Dans repository/InMemoryUserRepository.java
@Repository
public class InMemoryUserRepository {

    // On utilise une ConcurrentHashMap pour la thread-safety
    private final Map<String, User> users = new ConcurrentHashMap<>();

    public Optional<User> findByEmail(String email) {
        return users.values().stream()
                .filter(user -> user.getEmail().equals(email))
                .findFirst();
    }

    public User save(User user) {
        if (user.getId() == null) {
            user.setId(UUID.randomUUID().toString());
        }
        users.put(user.getId(), user);
        return user;
    }

    public boolean existsByEmail(String email) {
        return users.values().stream()
                .anyMatch(user -> user.getEmail().equals(email));
    }
}
```

> **Pourquoi `ConcurrentHashMap` ?** Dans un serveur web, plusieurs requêtes peuvent arriver en même temps (multi-threading). Une `HashMap` classique n'est pas thread-safe et pourrait provoquer des corruptions de données en accès concurrent. `ConcurrentHashMap` gère cela automatiquement.

> **Pourquoi `Optional<User>` ?** Le type `Optional` force l'appelant à gérer explicitement le cas où l'utilisateur n'existe pas. C'est bien plus sûr que de retourner `null`, qui provoquerait un `NullPointerException` si on oublie de le vérifier.

### 4.3 Les composants du flux

<tabs>
<tab title="JwtService">
C'est une classe utilitaire qui gère toute la logique liée aux JWT : génération, extraction des claims, et validation.

```java
// Dans service/JwtService.java
@Service
public class JwtService {

    // La clé secrète utilisée pour signer les tokens.
    // IMPORTANT : En production, cette clé doit être dans un fichier
    // de configuration externe (application.yml) ou un gestionnaire de secrets,
    // JAMAIS en dur dans le code source !
    private static final String SECRET_KEY = "404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970";

    // Durée de validité du token : 24 heures (en millisecondes)
    private static final long JWT_EXPIRATION = 1000 * 60 * 24;

    /**
     * Extrait le username (email) du token JWT.
     * C'est le "subject" (sub) du payload.
     */
    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    /**
     * Méthode générique pour extraire n'importe quel claim du token.
     * Utilise un Function<Claims, T> pour être flexible.
     */
    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }

    /**
     * Génère un token JWT pour un utilisateur donné.
     * Le token contient :
     * - subject : l'email de l'utilisateur
     * - issuedAt : la date de création
     * - expiration : la date d'expiration
     * - signature : la signature avec notre clé secrète
     */
    public String generateToken(UserDetails userDetails) {
        return generateToken(new HashMap<>(), userDetails);
    }

    /**
     * Surcharge permettant d'ajouter des claims supplémentaires
     * (par ex: rôles, permissions, etc.)
     */
    public String generateToken(
            Map<String, Object> extraClaims,
            UserDetails userDetails
    ) {
        return Jwts
                .builder()
                .setClaims(extraClaims)                           // Claims personnalisés
                .setSubject(userDetails.getUsername())             // L'identité (email)
                .setIssuedAt(new Date(System.currentTimeMillis())) // Date de création
                .setExpiration(new Date(System.currentTimeMillis() + JWT_EXPIRATION)) // Expiration
                .signWith(getSignInKey(), SignatureAlgorithm.HS256) // Signature HMAC-SHA256
                .compact();                                        // Construit la chaîne finale
    }

    /**
     * Vérifie qu'un token est valide :
     * 1. Le username dans le token correspond à l'utilisateur
     * 2. Le token n'est pas expiré
     */
    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return (username.equals(userDetails.getUsername())) && !isTokenExpired(token);
    }

    /**
     * Vérifie si le token est expiré en comparant la date d'expiration
     * avec la date actuelle.
     */
    private boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }

    private Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    /**
     * Décode et vérifie le token, puis retourne tous les claims.
     * Si la signature est invalide ou le token malformé,
     * une exception sera levée automatiquement par JJWT.
     */
    private Claims extractAllClaims(String token) {
        return Jwts
                .parserBuilder()
                .setSigningKey(getSignInKey())  // La même clé que pour la signature
                .build()
                .parseClaimsJws(token)           // Parse et vérifie la signature
                .getBody();                      // Retourne le payload (claims)
    }

    /**
     * Convertit notre clé secrète (String hexadécimale) en objet Key
     * utilisable par l'algorithme HMAC-SHA.
     */
    private Key getSignInKey() {
        byte[] keyBytes = Decoders.BASE64.decode(SECRET_KEY);
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

**Imports nécessaires :**
```java
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import java.security.Key;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;
```

> **Point pédagogique – La méthode `extractClaim` :**
> Cette méthode utilise les **Generics** et les **Functional Interfaces** de Java. `Function<Claims, T>` signifie "une fonction qui prend un objet `Claims` et retourne quelque chose de type `T`". Quand on écrit `Claims::getSubject`, on passe une référence vers la méthode `getSubject()`. C'est équivalent à écrire `(claims) -> claims.getSubject()`. Ce pattern permet d'extraire n'importe quel claim avec une seule méthode générique.

</tab>
<tab title="UserDetailsService">
C'est le pont entre Spring Security et notre système d'utilisateurs.

```java
// Dans ApplicationConfig.java
@Bean
public UserDetailsService userDetailsService() {
    return username -> userRepository.findByEmail(username)
            .orElseThrow(() -> new UsernameNotFoundException("Utilisateur non trouvé"));
}
```

Nous créons un bean simple qui utilise un `UserRepository` (que nous simulerons en mémoire pour l'instant) pour trouver
un utilisateur.

> **Pourquoi cette syntaxe lambda ?** `UserDetailsService` est une interface fonctionnelle (elle n'a qu'une seule méthode abstraite : `loadUserByUsername(String username)`). On peut donc la définir avec un lambda. C'est équivalent à écrire une classe anonyme complète, mais en beaucoup plus concis.

> **Que se passe-t-il si l'utilisateur n'existe pas ?** L'exception `UsernameNotFoundException` est capturée par Spring Security qui renvoie automatiquement une erreur 401 (Unauthorized) au client.

</tab>
<tab title="AuthenticationController">
Le contrôleur pour les endpoints publics d'inscription et de connexion.

```java
// Dans controller/AuthenticationController.java
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthenticationController {

    private final AuthenticationService authenticationService;

    @PostMapping("/register")
    public ResponseEntity<AuthenticationResponse> register(
            @RequestBody RegisterRequest request
    ) {
        return ResponseEntity.ok(authenticationService.register(request));
    }

    @PostMapping("/login")
    public ResponseEntity<AuthenticationResponse> authenticate(
            @RequestBody AuthenticationRequest request
    ) {
        return ResponseEntity.ok(authenticationService.authenticate(request));
    }
}
```

> **Remarque :** Ce contrôleur est volontairement très simple. Toute la logique est déléguée à `AuthenticationService`. C'est une bonne pratique : le contrôleur ne fait que recevoir la requête et retourner la réponse. La logique métier est dans le service.

</tab>
<tab title="AuthenticationService">
Le service qui contient la logique métier d'inscription et de connexion.

```java
// Dans service/AuthenticationService.java
@Service
@RequiredArgsConstructor
public class AuthenticationService {

    private final InMemoryUserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;

    /**
     * Inscription d'un nouvel utilisateur.
     * 1. Crée l'utilisateur avec le mot de passe hashé
     * 2. Sauvegarde l'utilisateur
     * 3. Génère un token JWT
     * 4. Retourne le token
     */
    public AuthenticationResponse register(RegisterRequest request) {
        // Vérifier si l'email est déjà utilisé
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Un compte avec cet email existe déjà");
        }

        var user = User.builder()
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword())) // HACHAGE !
                .build();

        userRepository.save(user);

        var jwtToken = jwtService.generateToken(user);
        return AuthenticationResponse.builder()
                .token(jwtToken)
                .build();
    }

    /**
     * Connexion d'un utilisateur existant.
     * 1. Authentifie via AuthenticationManager (vérifie email + mot de passe)
     * 2. Si succès, récupère l'utilisateur
     * 3. Génère un nouveau token JWT
     * 4. Retourne le token
     */
    public AuthenticationResponse authenticate(AuthenticationRequest request) {
        // AuthenticationManager vérifie les identifiants.
        // Si invalides, il lève une AuthenticationException → 401 automatique
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getEmail(),
                        request.getPassword()
                )
        );

        // Si on arrive ici, l'authentification a réussi
        var user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(); // Ne devrait jamais arriver car on vient de s'authentifier

        var jwtToken = jwtService.generateToken(user);
        return AuthenticationResponse.builder()
                .token(jwtToken)
                .build();
    }
}
```

> **Point clé – `passwordEncoder.encode()` vs `passwordEncoder.matches()` :**
> - À l'inscription, on utilise `encode()` pour hacher le mot de passe avant de le stocker.
> - À la connexion, c'est l'`AuthenticationManager` qui utilise en interne `matches()` pour comparer le mot de passe en clair envoyé par l'utilisateur avec le hash stocké.
> - On ne décode **jamais** un hash BCrypt. La comparaison se fait toujours dans le sens "clair → hash → comparaison".

> **Pourquoi retourner un token dès l'inscription ?** C'est une question de UX (User Experience). Si l'utilisateur vient de s'inscrire, il est logique de le considérer comme authentifié immédiatement, plutôt que de lui demander de se reconnecter. C'est un choix de conception, pas une obligation.

</tab>
<tab title="JwtAuthenticationFilter">
Le filtre qui s'exécute **à chaque requête HTTP**. C'est le gardien de notre API.

```java
// Dans config/JwtAuthenticationFilter.java
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain
    ) throws ServletException, IOException {

        // 1. Récupérer le header Authorization
        final String authHeader = request.getHeader("Authorization");

        // 2. Si pas de header ou pas de Bearer → passer au filtre suivant
        //    (la requête sera rejetée plus tard par Spring Security si l'endpoint est protégé)
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        // 3. Extraire le token (tout ce qui vient après "Bearer ")
        final String jwt = authHeader.substring(7);

        // 4. Extraire le username (email) du token
        final String userEmail = jwtService.extractUsername(jwt);

        // 5. Si on a un email ET que l'utilisateur n'est pas déjà authentifié
        //    dans le contexte de sécurité (évite de refaire le travail)
        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {

            // 6. Charger les détails de l'utilisateur depuis notre repository
            UserDetails userDetails = this.userDetailsService.loadUserByUsername(userEmail);

            // 7. Vérifier que le token est valide
            if (jwtService.isTokenValid(jwt, userDetails)) {

                // 8. Créer un objet Authentication avec les détails de l'utilisateur
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                                userDetails,     // Principal (l'identité)
                                null,            // Credentials (null car on n'a plus besoin du mdp)
                                userDetails.getAuthorities() // Les rôles/permissions
                        );

                // 9. Attacher les détails de la requête web
                authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request)
                );

                // 10. Mettre l'authentification dans le SecurityContextHolder
                //     → Spring Security sait maintenant QUI fait la requête
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        // 11. Passer au filtre suivant dans la chaîne
        filterChain.doFilter(request, response);
    }
}
```

**Imports nécessaires :**
```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import java.io.IOException;
```

> **Pourquoi `OncePerRequestFilter` ?** Spring garantit que ce filtre ne s'exécutera qu'**une seule fois** par requête. Dans certains cas (forwarding interne, par exemple), un filtre classique pourrait être appelé plusieurs fois. `OncePerRequestFilter` évite ce problème.

> **Ligne 7 – `authHeader.substring(7)` :** Le header ressemble à `"Bearer eyJhbGciOiJIUzI1..."`. On coupe les 7 premiers caractères (`"Bearer "`, avec l'espace) pour ne garder que le token pur.

> **Ligne 5 – Vérification `getAuthentication() == null` :** C'est une optimisation. Si un autre filtre a déjà authentifié l'utilisateur (cas improbable dans notre configuration, mais possible), on ne refait pas le travail.

Il faut ensuite "brancher" ce filtre dans notre `SecurityConfig` avant le filtre d'authentification principal.

```java
// Dans SecurityConfig, ajouter addFilterBefore en fin de la chaine de filtre
@Bean
public SecurityFilterChain CustomSecurityFilterChain(HttpSecurity http) throws Exception {
    http
            .csrf(AbstractHttpConfigurer::disable)
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/auth/**").permitAll()
                    .requestMatchers(HttpMethod.GET, "/api/tasks/**").permitAll()
                    .anyRequest().authenticated()
            )
            .sessionManagement(sess -> sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);

    return http.build();
}
```

</tab>
</tabs>

### 4.4 La configuration complète `ApplicationConfig`

Cette classe regroupe tous les beans nécessaires au fonctionnement de Spring Security :

```java
// Dans config/ApplicationConfig.java
@Configuration
@RequiredArgsConstructor
public class ApplicationConfig {

    private final InMemoryUserRepository userRepository;

    /**
     * Bean qui indique à Spring Security comment charger un utilisateur.
     * Utilisé par le AuthenticationManager et par notre JwtAuthenticationFilter.
     */
    @Bean
    public UserDetailsService userDetailsService() {
        return username -> userRepository.findByEmail(username)
                .orElseThrow(() -> new UsernameNotFoundException("Utilisateur non trouvé"));
    }

    /**
     * Le provider qui relie le UserDetailsService et le PasswordEncoder.
     * C'est lui qui effectue la vérification "email + mot de passe"
     * lors de la connexion.
     *
     * Note : Depuis Spring Security 6.x, le constructeur de
     * DaoAuthenticationProvider accepte directement le UserDetailsService
     * en paramètre, ce qui remplace l'ancien appel à setUserDetailsService().
     */
    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider(userDetailsService());
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
    }

    /**
     * Le gestionnaire d'authentification.
     * C'est l'objet que notre AuthenticationService utilise pour
     * vérifier les identifiants lors du login.
     */
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    /**
     * L'encodeur de mot de passe. BCrypt est le standard de l'industrie.
     */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

Il faut ensuite référencer AuthenticationProvider dans SecurityConfig pour indiquer la stratégie d'authentification 
adoptée (comment récupérer un UserDetails et quel encodeur utiliser pour comparer les mots de passe).

```java
@Bean
    public SecurityFilterChain CustomSecurityFilterChain(HttpSecurity http) throws Exception {
        http
                .csrf(AbstractHttpConfigurer::disable)
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/tasks/**").permitAll()
                        .anyRequest().authenticated()
                )
                .sessionManagement(sess -> sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authenticationProvider(authenticationProvider)
                .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
```

> **Comment tout cela s'enchaîne-t-il ?**
>
> Lors d'un **login** :
> 1. `AuthenticationController` reçoit email + mot de passe
> 2. `AuthenticationService` appelle `authenticationManager.authenticate()`
> 3. `AuthenticationManager` délègue au `AuthenticationProvider`
> 4. `AuthenticationProvider` utilise `UserDetailsService` pour charger l'utilisateur
> 5. `AuthenticationProvider` utilise `PasswordEncoder` pour comparer les mots de passe
> 6. Si tout est OK, l'authentification réussit → on génère un JWT
>
> Lors d'une **requête protégée** :
> 1. `JwtAuthenticationFilter` intercepte la requête
> 2. Il extrait le token du header `Authorization`
> 3. Il utilise `JwtService` pour extraire l'email et valider le token
> 4. Il utilise `UserDetailsService` pour charger l'utilisateur
> 5. Il place l'authentification dans le `SecurityContextHolder`
> 6. La requête continue vers le contrôleur

### Exercice 1 : Protéger les endpoints des tâches

Actuellement, tous les endpoints sont soit publics, soit nécessitent une authentification. Modifiez le
`SecurityFilterChain` pour que les requêtes `GET /api/tasks` soient publiques, mais que les requêtes `POST`, `PUT`,
`DELETE` sur `/api/tasks` nécessitent une authentification.

#### Correction exercice 1 {collapsible='true'}

```java
// Dans SecurityConfig.java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
            .csrf(AbstractHttpConfigurer::disable)
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/auth/**").permitAll()
                    .requestMatchers(HttpMethod.GET, "/api/tasks", "/api/tasks/**").permitAll()
                    .requestMatchers(HttpMethod.POST, "/api/tasks").authenticated()
                    .requestMatchers(HttpMethod.PUT, "/api/tasks/**").authenticated()
                    .requestMatchers(HttpMethod.DELETE, "/api/tasks/**").authenticated()
                    .anyRequest().authenticated() // Une bonne pratique pour couvrir les cas oubliés
            )
    // ... reste de la configuration
    return http.build();
}
```

*Note : L'ordre des `requestMatchers` est important. Les règles les plus spécifiques doivent venir avant les plus
générales.*

> **Pourquoi cette granularité par méthode HTTP ?** C'est le principe du **moindre privilège**. Un utilisateur non authentifié peut consulter les tâches (lecture seule), mais il doit prouver son identité pour les modifier. C'est un pattern très courant dans les API publiques (ex: GitHub permet de voir les repos publics sans authentification, mais il faut être connecté pour créer un repo).

---

## TP 5 : Sécurisation Complète de l'API

Ce TP est plus long et technique. Il consiste à implémenter tout le flux de sécurité que nous venons de décrire.

### Étape 1 : Dépendances et Entités

1. Ajoutez les dépendances `spring-boot-starter-security` et `jjwt` au `pom.xml`.
2. Créez une classe `User` dans le package `model`. Pour l'instant, elle n'a pas besoin d'implémenter `UserDetails`.
   Champs : `id`, `email`, `password`.
3. Créez des DTOs pour l'authentification : `RegisterRequest`, `AuthenticationRequest` et `AuthenticationResponse` (qui
   contiendra le token).

### Étape 2 : Configuration de Base

1. Créez une classe `ApplicationConfig` et définissez-y le bean `PasswordEncoder` (BCrypt).
2. Créez un `UserRepository` simulé en mémoire (`InMemoryUserRepository`) avec une `Map<String, User>` pour stocker les
   utilisateurs. Implémentez une méthode `findByEmail(String email)`.
3. Dans `ApplicationConfig`, créez le bean `UserDetailsService` qui utilise votre `InMemoryUserRepository`.
4. Créez un bean `AuthenticationManager` dans `ApplicationConfig`. C'est un composant de Spring Security qui gère l'
   authentification.

### Étape 3 : Service JWT et Filtre

1. Créez le `JwtService` pour générer, extraire les claims et valider les tokens. Mettez la clé secrète en constante
   pour le moment.
2. Créez le `JwtAuthenticationFilter` qui intercepte les requêtes, valide le token et met à jour le contexte de
   sécurité.

### Étape 4 : Configuration de la Sécurité HTTP

1. Créez la classe `SecurityConfig`.
2. Définissez le bean `SecurityFilterChain`.
3. Configurez-le pour :
    * Désactiver CSRF.
    * Rendre `/api/auth/**` public.
    * Protéger toutes les autres routes (`/api/tasks/**`).
    * Utiliser une politique de session `STATELESS`.
    * Ajouter votre `JwtAuthenticationFilter` avant le filtre `UsernamePasswordAuthenticationFilter`.

### Étape 5 : Controller d'Authentification

1. Créez un `AuthenticationService` qui contient la logique pour s'inscrire (hacher le mot de passe, sauvegarder
   l'utilisateur) et se connecter.
2. Créez l'`AuthenticationController` avec les endpoints `/register` et `/login` qui appellent ce service.

### Étape 6 : Tests complets

1. Lancez l'application.
2. Essayez d'accéder à `GET /api/tasks`. Vous devriez recevoir une erreur `401 Unauthorized` (ou `403 Forbidden` selon
   la config).
3. Utilisez `POST /api/auth/register` pour créer un nouvel utilisateur.
4. Utilisez `POST /api/auth/login` avec les mêmes identifiants. Vous devriez recevoir un token JWT en réponse.
5. Copiez ce token. Refaites l'appel à `GET /api/tasks`, mais cette fois en ajoutant le header
   `Authorization: Bearer <votre_token>`. La requête devrait réussir.

### Correction TP 5 {collapsible='true'}

Ce TP demande d'assembler toutes les pièces du puzzle sécurité. Avant de plonger dans le code, prenons du recul pour comprendre **comment toutes ces classes sont reliées entre elles**, puis **dans quel ordre elles s'appellent** lors des scénarios concrets.

#### Vue d'ensemble : le diagramme de classes

Ce diagramme montre les **liens statiques** entre les classes — c'est-à-dire "qui connaît qui" et "qui dépend de qui". C'est la carte du territoire avant d'explorer chaque pièce.

```mermaid
classDiagram
    direction TB

    class User {
        -String id
        -String email
        -String password
        +getAuthorities() Collection
        +getUsername() String
    }
    class UserDetails {
        <<interface>>
        +getUsername() String
        +getPassword() String
        +getAuthorities() Collection
    }
    User ..|> UserDetails : implémente

    class RegisterRequest {
        -String email
        -String password
    }
    class AuthenticationRequest {
        -String email
        -String password
    }
    class AuthenticationResponse {
        -String token
    }

    class InMemoryUserRepository {
        -Map~String,User~ users
        +findByEmail(email) Optional~User~
        +save(user) User
        +existsByEmail(email) boolean
    }

    class JwtService {
        -String SECRET_KEY
        -long JWT_EXPIRATION
        +extractUsername(token) String
        +generateToken(userDetails) String
        +isTokenValid(token, userDetails) boolean
    }

    class AuthenticationService {
        +register(request) AuthenticationResponse
        +authenticate(request) AuthenticationResponse
    }
    AuthenticationService --> InMemoryUserRepository : stocke/cherche les users
    AuthenticationService --> PasswordEncoder : encode les mots de passe
    AuthenticationService --> JwtService : génère les tokens
    AuthenticationService --> AuthenticationManager : vérifie les identifiants

    class AuthenticationController {
        +register(request) ResponseEntity
        +authenticate(request) ResponseEntity
    }
    AuthenticationController --> AuthenticationService : délègue la logique

    class JwtAuthenticationFilter {
        +doFilterInternal(request, response, chain) void
    }
    JwtAuthenticationFilter --> JwtService : extrait et valide les tokens
    JwtAuthenticationFilter --> UserDetailsService : charge l'utilisateur

    class ApplicationConfig {
        +userDetailsService() UserDetailsService
        +authenticationProvider() AuthenticationProvider
        +authenticationManager() AuthenticationManager
        +passwordEncoder() PasswordEncoder
    }
    ApplicationConfig --> InMemoryUserRepository : utilise pour charger les users

    class SecurityConfig {
        +securityFilterChain(http) SecurityFilterChain
    }
    SecurityConfig --> JwtAuthenticationFilter : branche le filtre JWT
    SecurityConfig --> AuthenticationProvider : configure le provider

    class PasswordEncoder {
        <<interface>>
    }
    class AuthenticationManager {
        <<interface>>
    }
    class UserDetailsService {
        <<interface>>
    }
```

> **Comment lire ce diagramme ?** Les flèches pleines (`-->`) signifient "utilise" ou "dépend de". Les flèches pointillées (`..|>`) signifient "implémente une interface". Remarquez que `AuthenticationService` est au centre : il dépend de 4 composants différents. C'est la classe qui orchestre tout le flux d'authentification.

#### Scénario 1 : Inscription d'un nouvel utilisateur (`POST /api/auth/register`)

Ce diagramme de séquence montre **l'ordre exact des appels** quand un utilisateur s'inscrit.

```mermaid
sequenceDiagram
    actor Client
    participant Controller as AuthenticationController
    participant Service as AuthenticationService
    participant Repo as InMemoryUserRepository
    participant Encoder as PasswordEncoder
    participant JWT as JwtService

    Client->>Controller: POST /api/auth/register<br/>{"email":"...", "password":"..."}
    Note over Controller: @PostMapping("/register")<br/>Reçoit le RegisterRequest

    Controller->>Service: register(request)

    Service->>Repo: existsByEmail(email)
    Repo-->>Service: false (email disponible)

    Note over Service: Construit l'objet User<br/>avec User.builder()

    Service->>Encoder: encode("password123")
    Note over Encoder: BCrypt génère un salt aléatoire<br/>puis hache le mot de passe
    Encoder-->>Service: "$2a$10$xK7Gz..."

    Note over Service: Le User est créé avec<br/>le mot de passe HACHÉ

    Service->>Repo: save(user)
    Note over Repo: Génère un UUID comme ID<br/>et stocke dans la Map
    Repo-->>Service: user (avec id généré)

    Service->>JWT: generateToken(user)
    Note over JWT: Crée le JWT avec :<br/>sub=email, iat=maintenant,<br/>exp=maintenant+24h<br/>puis signe avec HMAC-SHA256
    JWT-->>Service: "eyJhbGciOi..."

    Service-->>Controller: AuthenticationResponse(token)
    Controller-->>Client: 200 OK {"token":"eyJhbGciOi..."}
    Note over Client: Le client stocke ce token<br/>pour les requêtes futures
```

#### Scénario 2 : Connexion d'un utilisateur existant (`POST /api/auth/login`)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as AuthenticationController
    participant Service as AuthenticationService
    participant AuthMgr as AuthenticationManager
    participant Provider as DaoAuthenticationProvider
    participant UDS as UserDetailsService
    participant Encoder as PasswordEncoder
    participant Repo as InMemoryUserRepository
    participant JWT as JwtService

    Client->>Controller: POST /api/auth/login<br/>{"email":"...", "password":"..."}
    Controller->>Service: authenticate(request)

    Service->>AuthMgr: authenticate(UsernamePasswordAuthenticationToken)
    Note over AuthMgr: Délègue au Provider<br/>configuré dans ApplicationConfig

    AuthMgr->>Provider: authenticate(token)
    Provider->>UDS: loadUserByUsername(email)
    UDS->>Repo: findByEmail(email)
    Repo-->>UDS: Optional<User>
    UDS-->>Provider: UserDetails (le User trouvé)

    Provider->>Encoder: matches("password123", "$2a$10$xK7Gz...")
    Note over Encoder: BCrypt recalcule le hash<br/>avec le salt stocké et compare
    Encoder-->>Provider: true ✓

    Provider-->>AuthMgr: Authentication réussie
    AuthMgr-->>Service: (pas d'exception = succès)

    Note over Service: Si on arrive ici,<br/>les identifiants sont corrects

    Service->>Repo: findByEmail(email)
    Repo-->>Service: User

    Service->>JWT: generateToken(user)
    JWT-->>Service: "eyJhbGciOi..."

    Service-->>Controller: AuthenticationResponse(token)
    Controller-->>Client: 200 OK {"token":"eyJhbGciOi..."}
```

> **Point clé :** Remarquez que `AuthenticationManager` ne vérifie pas les identifiants lui-même. Il **délègue** au `DaoAuthenticationProvider`, qui à son tour utilise `UserDetailsService` pour charger l'utilisateur, et `PasswordEncoder` pour comparer les mots de passe. C'est le principe du **Chain of Responsibility** : chaque composant a une responsabilité unique.

#### Scénario 3 : Accès à une ressource protégée (`GET /api/tasks`)

```mermaid
sequenceDiagram
    actor Client
    participant Filter as JwtAuthenticationFilter
    participant JWT as JwtService
    participant UDS as UserDetailsService
    participant Repo as InMemoryUserRepository
    participant Context as SecurityContextHolder
    participant Controller as TaskController
    participant TaskSvc as TaskService

    Client->>Filter: GET /api/tasks<br/>Authorization: Bearer eyJhbGciOi...

    Note over Filter: Étape 1 : Extraire le header

    Filter->>Filter: authHeader = "Bearer eyJhbGciOi..."
    Filter->>Filter: jwt = authHeader.substring(7)
    Note over Filter: Coupe "Bearer " (7 caractères)<br/>pour ne garder que le token

    Filter->>JWT: extractUsername(jwt)
    Note over JWT: Décode le payload du JWT<br/>Vérifie la signature au passage<br/>Retourne le claim "sub"
    JWT-->>Filter: "user@example.com"

    Filter->>Filter: SecurityContextHolder.getAuthentication() == null ?
    Note over Filter: Vérifie que personne n'a<br/>déjà authentifié cet utilisateur<br/>dans cette requête

    Filter->>UDS: loadUserByUsername("user@example.com")
    UDS->>Repo: findByEmail("user@example.com")
    Repo-->>UDS: User
    UDS-->>Filter: UserDetails

    Filter->>JWT: isTokenValid(jwt, userDetails)
    Note over JWT: 1. username du token == username du user ?<br/>2. token pas expiré ?
    JWT-->>Filter: true ✓

    Note over Filter: Crée un objet Authentication<br/>et le place dans le contexte

    Filter->>Context: setAuthentication(authToken)
    Note over Context: Spring Security sait<br/>maintenant QUI fait la requête

    Filter->>Controller: doFilter → la requête continue
    Controller->>TaskSvc: getAllTasks()
    TaskSvc-->>Controller: List<TaskDTO>
    Controller-->>Client: 200 OK [...]
```

#### Scénario 4 : Accès refusé (pas de token)

```mermaid
sequenceDiagram
    actor Client
    participant Filter as JwtAuthenticationFilter
    participant Security as Spring Security

    Client->>Filter: GET /api/tasks<br/>(pas de header Authorization)

    Filter->>Filter: authHeader == null ?
    Note over Filter: Oui → pas de token<br/>On ne bloque PAS ici !<br/>On laisse passer au filtre suivant

    Filter->>Security: filterChain.doFilter(request, response)
    Note over Security: Spring Security vérifie :<br/>cet endpoint est-il protégé ?<br/>→ Oui (.anyRequest().authenticated())<br/>→ L'utilisateur est-il authentifié ?<br/>→ Non (SecurityContextHolder est vide)

    Security-->>Client: 403 Forbidden
    Note over Client: Le client reçoit une erreur<br/>car il n'a pas fourni de token
```

> **Pourquoi le filtre ne bloque-t-il pas directement ?** C'est un choix de conception important. Le filtre JWT ne dit pas "pas de token = refus". Il dit "pas de token = je n'ai rien à faire". C'est **Spring Security** qui décide ensuite si l'endpoint nécessite une authentification ou non. Cela permet d'avoir des endpoints publics (`/api/auth/**`) qui traversent le filtre sans problème.

---

Voici maintenant le code complet de **chaque classe**, avec des commentaires détaillés.

**Structure des fichiers :**

```
src/main/java/com/example/doitnow/
├── config/
│   ├── ApplicationConfig.java      ← Fabrique les beans de sécurité
│   ├── JwtAuthenticationFilter.java ← Intercepte CHAQUE requête HTTP
│   └── SecurityConfig.java          ← Définit les règles d'accès
├── controller/
│   └── AuthenticationController.java ← Endpoints /register et /login
├── dto/auth/
│   ├── AuthenticationRequest.java   ← Données envoyées pour le login
│   ├── AuthenticationResponse.java  ← Token JWT retourné au client
│   └── RegisterRequest.java         ← Données envoyées pour l'inscription
├── model/
│   └── User.java                    ← L'entité utilisateur (implémente UserDetails)
├── repository/
│   └── InMemoryUserRepository.java  ← Stockage temporaire en mémoire
└── service/
    ├── AuthenticationService.java   ← Logique métier (inscription + connexion)
    └── JwtService.java              ← Fabrique et vérifie les tokens JWT
```

---

#### `model/User.java`

```java
package com.example.doitnow.model;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.List;

// --- Annotations Lombok ---
// @Data       → Génère automatiquement getters, setters, toString(), equals(), hashCode()
// @Builder    → Permet de construire un User avec : User.builder().email("...").build()
// @NoArgsConstructor → Constructeur vide (requis par certains frameworks comme Jackson)
// @AllArgsConstructor → Constructeur avec tous les champs
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
// POURQUOI implements UserDetails ?
// Spring Security ne connaît pas notre classe User. Il travaille avec l'interface
// UserDetails, qui est son "contrat" pour représenter un utilisateur.
// En implémentant cette interface, on dit à Spring Security :
// "Voici comment récupérer le nom d'utilisateur, le mot de passe et les droits
// à partir de MON modèle User."
public class User implements UserDetails {

    private String id;
    private String email;
    private String password;

    // POURQUOI cette méthode ?
    // Spring Security utilise les "authorities" (rôles/permissions) pour décider
    // si un utilisateur a le droit d'accéder à une ressource.
    // Exemple : hasRole("ADMIN") vérifie si getAuthorities() contient "ROLE_ADMIN".
    // Pour l'instant, on n'a pas de système de rôles → liste vide.
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(); // Pas de rôles pour le moment
    }

    // POURQUOI retourner email ?
    // Spring Security appelle getUsername() pour identifier l'utilisateur.
    // Dans notre application, l'identifiant unique est l'email, pas un "username".
    // Cette méthode fait le pont entre la convention de Spring ("username")
    // et notre choix de conception ("email").
    @Override
    public String getUsername() {
        return email;
    }

    // Les 4 méthodes suivantes permettent de gérer des cas avancés :
    // - Compte expiré (abonnement terminé)
    // - Compte verrouillé (trop de tentatives de login)
    // - Identifiants expirés (forcer le changement de mot de passe)
    // - Compte désactivé (banni par un admin)
    // On retourne true partout = pas de restrictions pour l'instant.
    @Override
    public boolean isAccountNonExpired() { return true; }
    @Override
    public boolean isAccountNonLocked() { return true; }
    @Override
    public boolean isCredentialsNonExpired() { return true; }
    @Override
    public boolean isEnabled() { return true; }
}
```

---

#### `dto/auth/RegisterRequest.java`

```java
package com.example.doitnow.dto.auth;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

// POURQUOI un DTO séparé du modèle User ?
// 1. SÉCURITÉ : Si on recevait directement un User, le client pourrait
//    envoyer un champ "id" ou "authorities" et manipuler nos données.
//    Le DTO n'expose QUE les champs nécessaires (email + password).
// 2. DÉCOUPLAGE : Le modèle User pourrait évoluer (ajout de rôles, avatar...)
//    sans que le format d'inscription change.
// 3. CLARTÉ : En lisant le code, on sait immédiatement quelles données
//    sont attendues pour une inscription.
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class RegisterRequest {
    private String email;
    private String password;
    // Le mot de passe arrive ici en CLAIR. C'est normal : il voyage via HTTPS.
    // C'est dans le Service qu'on le hachera AVANT de le stocker.
}
```

---

#### `dto/auth/AuthenticationRequest.java`

```java
package com.example.doitnow.dto.auth;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

// POURQUOI un DTO distinct de RegisterRequest alors qu'ils sont identiques ?
// Aujourd'hui oui, mais demain RegisterRequest pourrait avoir :
// - confirmPassword (confirmation du mot de passe)
// - firstName, lastName
// - acceptTerms (case à cocher CGU)
// Séparer maintenant évite un refactoring douloureux plus tard.
// C'est le principe SOLID "Single Responsibility" : chaque classe a UN rôle.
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

#### `dto/auth/AuthenticationResponse.java`

```java
package com.example.doitnow.dto.auth;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

// Ce DTO est la réponse renvoyée au client après un register ou un login.
// Il ne contient QUE le token JWT.
// POURQUOI pas l'email, l'id, les rôles... ?
// Parce que toutes ces infos sont DÉJÀ DANS le token JWT !
// Le client peut décoder le payload (Base64) pour les lire.
// Cela évite de la redondance et respecte le principe DRY (Don't Repeat Yourself).
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AuthenticationResponse {
    private String token;
    // Ce token ressemble à : "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOi..."
    // Le client doit le stocker (localStorage, cookie, etc.)
    // et l'envoyer dans le header "Authorization: Bearer <token>"
    // à CHAQUE requête vers un endpoint protégé.
}
```

---

#### `repository/InMemoryUserRepository.java`

```java
package com.example.doitnow.repository;

import com.example.doitnow.model.User;
import org.springframework.stereotype.Repository;

import java.util.Map;
import java.util.Optional;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;

// @Repository : Indique à Spring que cette classe gère la persistance des données.
// Spring la détecte automatiquement et crée une instance injectable.
@Repository
public class InMemoryUserRepository {

    // POURQUOI ConcurrentHashMap et pas HashMap ?
    // Un serveur web traite plusieurs requêtes EN MÊME TEMPS (multi-threading).
    // Si deux utilisateurs s'inscrivent au même instant :
    //   - HashMap       → risque de corruption (données perdues, crash)
    //   - ConcurrentHashMap → accès synchronisé, chaque opération est thread-safe
    // C'est un réflexe à avoir dès qu'on stocke des données partagées.
    //
    // La clé est l'ID de l'utilisateur, la valeur est l'objet User.
    private final Map<String, User> users = new ConcurrentHashMap<>();

    // POURQUOI Optional<User> et pas User ?
    // Optional force l'appelant à gérer le cas "utilisateur introuvable".
    // Sans Optional, on retournerait null, et l'appelant pourrait oublier
    // de vérifier → NullPointerException en production.
    // Avec Optional, le compilateur OBLIGE à écrire .orElseThrow() ou .ifPresent().
    public Optional<User> findByEmail(String email) {
        return users.values().stream()                    // Parcourt tous les users
                .filter(user -> user.getEmail().equals(email)) // Garde celui qui a le bon email
                .findFirst();                              // Retourne le premier trouvé (ou vide)
    }

    public User save(User user) {
        // Si l'utilisateur n'a pas encore d'ID, on en génère un.
        // UUID.randomUUID() produit un identifiant unique universel,
        // par exemple : "550e8400-e29b-41d4-a716-446655440000"
        // C'est garanti unique sans base de données ni séquence.
        if (user.getId() == null) {
            user.setId(UUID.randomUUID().toString());
        }
        users.put(user.getId(), user); // Ajoute ou remplace dans la Map
        return user;
    }

    // Méthode utilitaire pour vérifier si un email est déjà pris
    // AVANT de créer un nouvel utilisateur. Évite les doublons.
    public boolean existsByEmail(String email) {
        return users.values().stream()
                .anyMatch(user -> user.getEmail().equals(email)); // true si au moins un match
    }
}
```

---

#### `service/JwtService.java`

Voici comment les méthodes du JwtService s'enchaînent entre elles :

```mermaid
graph TD
    A[generateToken] -->|"appelle"| B["Jwts.builder()<br/>.setClaims()<br/>.setSubject()<br/>.setIssuedAt()<br/>.setExpiration()<br/>.signWith()<br/>.compact()"]
    B -->|"utilise"| C[getSignInKey]

    D[extractUsername] -->|"appelle"| E["extractClaim(token, Claims::getSubject)"]
    E -->|"appelle"| F[extractAllClaims]
    F -->|"utilise"| C

    G[isTokenValid] -->|"appelle"| D
    G -->|"appelle"| H[isTokenExpired]
    H -->|"appelle"| I["extractClaim(token, Claims::getExpiration)"]
    I -->|"appelle"| F

    style A fill:#4CAF50,color:#fff
    style G fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
```

> **Lecture du diagramme :** En vert, la méthode de **génération**. En bleu, la méthode de **validation**. En orange, la méthode d'**extraction**. Remarquez que `extractAllClaims` et `getSignInKey` sont les fondations communes à toutes les opérations.

```java
package com.example.doitnow.service;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import java.security.Key;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

// @Service : Indique à Spring que cette classe contient de la logique métier.
// Spring crée UNE seule instance (Singleton) et l'injecte partout où on en a besoin.
@Service
public class JwtService {

    // ⚠️ ATTENTION : En production, cette clé DOIT être externalisée
    // (dans application.yml, une variable d'environnement, ou un gestionnaire de secrets
    // comme HashiCorp Vault). La mettre en dur dans le code est un risque de sécurité
    // car elle sera visible dans le dépôt Git.
    //
    // Cette chaîne hexadécimale représente 256 bits (32 octets) de données.
    // C'est la taille minimale requise par l'algorithme HMAC-SHA256.
    private static final String SECRET_KEY =
            "404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970";

    // Durée de vie du token : 1000ms × 60 × 24 = 1 440 000 ms = 24 minutes
    // (Note : pour de vraies 24 heures, il faudrait 1000 * 60 * 60 * 24)
    private static final long JWT_EXPIRATION = 1000 * 60 * 24;

    // --- MÉTHODES PUBLIQUES (utilisées par le reste de l'application) ---

    // Extrait l'email de l'utilisateur depuis le token.
    // COMMENT : Le "subject" (sub) est un claim standard du JWT
    // qui contient l'identité du porteur du token.
    // Claims::getSubject est une "method reference" Java, équivalente à :
    // (claims) -> claims.getSubject()
    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    // Méthode GÉNÉRIQUE pour extraire N'IMPORTE QUEL claim du token.
    // POURQUOI générique ?
    // Plutôt que d'écrire extractUsername(), extractExpiration(), extractRoles()...
    // on écrit UNE seule méthode qui accepte une "fonction d'extraction" en paramètre.
    //
    // Le <T> signifie : "le type de retour dépend de la fonction qu'on me passe".
    //   - extractClaim(token, Claims::getSubject)     → retourne un String
    //   - extractClaim(token, Claims::getExpiration)   → retourne une Date
    //
    // Function<Claims, T> est une interface fonctionnelle : elle représente
    // une fonction qui prend un Claims en entrée et retourne un T en sortie.
    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);  // Décode le token entier
        return claimsResolver.apply(claims);             // Applique la fonction d'extraction
    }

    // Surcharge simplifiée : génère un token SANS claims supplémentaires.
    // POURQUOI deux méthodes generateToken ?
    // C'est le pattern "Overloading" (surcharge). La version simple appelle
    // la version complète avec une Map vide. Cela évite à l'appelant
    // de créer une HashMap vide à chaque fois.
    public String generateToken(UserDetails userDetails) {
        return generateToken(new HashMap<>(), userDetails);
    }

    // Version complète : génère un token avec des claims personnalisés.
    // Les extraClaims permettent d'ajouter des infos dans le payload du JWT,
    // par exemple : {"role": "ADMIN", "department": "IT"}
    public String generateToken(
            Map<String, Object> extraClaims,
            UserDetails userDetails
    ) {
        return Jwts
                .builder()                                         // Démarre la construction du JWT
                .setClaims(extraClaims)                            // Ajoute les claims personnalisés
                .setSubject(userDetails.getUsername())              // sub = l'email de l'utilisateur
                .setIssuedAt(new Date(System.currentTimeMillis())) // iat = date de création (maintenant)
                .setExpiration(new Date(                            // exp = date d'expiration
                        System.currentTimeMillis() + JWT_EXPIRATION))
                .signWith(getSignInKey(), SignatureAlgorithm.HS256) // Signe avec notre clé secrète
                // HMAC-SHA256 = algorithme symétrique : la même clé sert à signer ET à vérifier.
                .compact();                                        // Assemble le tout en une chaîne
        // Résultat : "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyQGV4YW1wbGUuY29tIi...signature"
    }

    // Vérifie qu'un token est valide. Deux conditions CUMULATIVES :
    // 1. L'email dans le token correspond à l'utilisateur qu'on a chargé
    //    (empêche d'utiliser le token de quelqu'un d'autre)
    // 2. Le token n'est pas expiré
    //    (empêche d'utiliser un vieux token volé indéfiniment)
    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return (username.equals(userDetails.getUsername())) && !isTokenExpired(token);
    }

    // --- MÉTHODES PRIVÉES (détails d'implémentation internes) ---

    private boolean isTokenExpired(String token) {
        // Compare la date d'expiration du token avec la date actuelle.
        // .before(new Date()) = "est-ce que l'expiration est AVANT maintenant ?"
        return extractExpiration(token).before(new Date());
    }

    private Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    // C'est LA méthode fondamentale : elle décode le token ET vérifie la signature.
    // Si le token est malformé ou falsifié, JJWT lève automatiquement une exception :
    //   - SignatureException     → signature invalide (token modifié)
    //   - ExpiredJwtException    → token expiré
    //   - MalformedJwtException  → format incorrect
    // Ces exceptions remontent et empêchent l'authentification.
    private Claims extractAllClaims(String token) {
        return Jwts
                .parserBuilder()
                .setSigningKey(getSignInKey())  // Fournit la clé pour VÉRIFIER la signature
                .build()
                .parseClaimsJws(token)           // Décode ET vérifie (si la signature ne colle pas → exception)
                .getBody();                      // Retourne le payload (les claims)
    }

    // Convertit notre clé secrète (chaîne hexadécimale) en objet Key
    // utilisable par l'algorithme de signature.
    // POURQUOI cette conversion ?
    // La chaîne SECRET_KEY est lisible par un humain, mais l'algorithme HMAC
    // a besoin d'un tableau de bytes bruts. Decoders.BASE64 fait cette conversion.
    private Key getSignInKey() {
        byte[] keyBytes = Decoders.BASE64.decode(SECRET_KEY);
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

---

#### `service/AuthenticationService.java`

```java
package com.example.doitnow.service;

import com.example.doitnow.dto.auth.AuthenticationRequest;
import com.example.doitnow.dto.auth.AuthenticationResponse;
import com.example.doitnow.dto.auth.RegisterRequest;
import com.example.doitnow.model.User;
import com.example.doitnow.repository.InMemoryUserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
// @RequiredArgsConstructor (Lombok) : Génère automatiquement un constructeur
// qui prend en paramètre TOUS les champs "final". Spring utilise ce constructeur
// pour injecter automatiquement les dépendances.
// C'est équivalent à écrire manuellement :
//   public AuthenticationService(InMemoryUserRepository repo, PasswordEncoder encoder, ...) {
//       this.userRepository = repo;
//       this.passwordEncoder = encoder;
//       ...
//   }
@RequiredArgsConstructor
public class AuthenticationService {

    // --- Les 4 dépendances injectées par Spring ---
    // "final" est OBLIGATOIRE ici pour 2 raisons :
    // 1. @RequiredArgsConstructor ne génère le constructeur que pour les champs final
    // 2. Cela garantit que ces dépendances ne seront jamais null après la construction

    private final InMemoryUserRepository userRepository; // Pour stocker/chercher les users
    private final PasswordEncoder passwordEncoder;       // Pour hacher les mots de passe (BCrypt)
    private final JwtService jwtService;                 // Pour générer les tokens JWT
    private final AuthenticationManager authenticationManager; // Pour vérifier email+mdp au login

    // ========================
    //      INSCRIPTION
    // ========================
    public AuthenticationResponse register(RegisterRequest request) {

        // ÉTAPE 1 : Vérifier que l'email n'est pas déjà utilisé.
        // POURQUOI ? Sans cette vérification, on pourrait créer deux comptes
        // avec le même email, et le login ne saurait plus lequel utiliser.
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Un compte avec cet email existe déjà");
            // TODO en production : créer une exception personnalisée (ex: EmailAlreadyExistsException)
            // et la gérer dans le GlobalExceptionHandler pour retourner un 409 Conflict.
        }

        // ÉTAPE 2 : Construire l'objet User.
        // On utilise le pattern Builder (fourni par @Builder de Lombok).
        // ATTENTION à la ligne .password() : on ne stocke JAMAIS le mot de passe en clair !
        // passwordEncoder.encode() applique BCrypt :
        //   "password123" → "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy"
        var user = User.builder()
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword())) // ← HACHAGE ici !
                .build();
        // Note : l'ID sera généré automatiquement par le repository (UUID).

        // ÉTAPE 3 : Sauvegarder dans le repository.
        userRepository.save(user);

        // ÉTAPE 4 : Générer un token JWT pour cet utilisateur.
        // POURQUOI dès l'inscription ? Pour que le client soit immédiatement
        // authentifié sans avoir à refaire un login. C'est un choix UX.
        var jwtToken = jwtService.generateToken(user);
        // "user" est un UserDetails (grâce à implements UserDetails)
        // → generateToken utilise user.getUsername() qui retourne l'email.

        // ÉTAPE 5 : Retourner le token au client.
        return AuthenticationResponse.builder()
                .token(jwtToken)
                .build();
    }

    // ========================
    //       CONNEXION
    // ========================
    public AuthenticationResponse authenticate(AuthenticationRequest request) {

        // ÉTAPE 1 : Vérifier les identifiants via Spring Security.
        // authenticationManager.authenticate() déclenche toute la chaîne :
        //   AuthenticationManager
        //     → DaoAuthenticationProvider
        //       → UserDetailsService.loadUserByUsername(email)
        //       → PasswordEncoder.matches(mdp_clair, mdp_haché)
        //
        // Si le mot de passe est FAUX → lève une AuthenticationException
        // → Spring Security renvoie automatiquement une erreur 401 au client.
        // Si le mot de passe est BON → la méthode retourne normalement.
        //
        // UsernamePasswordAuthenticationToken est un objet qui transporte
        // les identifiants (email + mot de passe en clair) à travers la chaîne.
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getEmail(),     // Le "username" (ici, l'email)
                        request.getPassword()   // Le mot de passe en clair
                )
        );

        // ÉTAPE 2 : Si on arrive ici, les identifiants sont corrects.
        // On récupère l'utilisateur pour générer le token.
        // .orElseThrow() sans argument lève un NoSuchElementException.
        // En pratique, cette exception ne devrait JAMAIS arriver car on vient
        // de prouver que l'utilisateur existe (authenticate a réussi).
        var user = userRepository.findByEmail(request.getEmail())
                .orElseThrow();

        // ÉTAPE 3 : Générer un NOUVEAU token JWT.
        // POURQUOI un nouveau token à chaque login ?
        // Parce que chaque token a une date d'expiration (exp).
        // Un nouveau login = un token frais avec une nouvelle expiration.
        var jwtToken = jwtService.generateToken(user);

        return AuthenticationResponse.builder()
                .token(jwtToken)
                .build();
    }
}
```

---

#### `config/JwtAuthenticationFilter.java`

```java
package com.example.doitnow.config;

import com.example.doitnow.service.JwtService;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

// @Component : Indique à Spring de créer une instance de cette classe.
// C'est nécessaire pour que SecurityConfig puisse l'injecter et le brancher
// dans la chaîne de filtres.
@Component
@RequiredArgsConstructor
// POURQUOI extends OncePerRequestFilter ?
// 1. C'est une classe abstraite de Spring qui garantit que notre filtre
//    s'exécute UNE SEULE FOIS par requête (même en cas de forwarding interne).
// 2. Elle nous oblige à implémenter doFilterInternal(), où on met notre logique.
// 3. Elle gère pour nous la mécanique du FilterChain (pas besoin de l'écrire).
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;             // Pour décoder et valider les tokens
    private final UserDetailsService userDetailsService; // Pour charger l'utilisateur depuis le repo

    // Cette méthode est appelée AUTOMATIQUEMENT à CHAQUE requête HTTP
    // qui arrive sur le serveur (GET, POST, PUT, DELETE, peu importe).
    // C'est le "gardien" qui vérifie le badge JWT avant de laisser entrer.
    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,   // La requête HTTP entrante
            @NonNull HttpServletResponse response,  // La réponse HTTP (on ne la modifie pas ici)
            @NonNull FilterChain filterChain        // La chaîne : les filtres suivants + le contrôleur
    ) throws ServletException, IOException {

        // ============================================================
        // ÉTAPE 1 : Récupérer le header "Authorization"
        // ============================================================
        // Le client doit envoyer : Authorization: Bearer eyJhbGciOi...
        final String authHeader = request.getHeader("Authorization");

        // ============================================================
        // ÉTAPE 2 : Vérifier la présence du token
        // ============================================================
        // Si pas de header OU si le header ne commence pas par "Bearer " :
        // → On ne peut rien faire → on passe au filtre suivant.
        //
        // IMPORTANT : On ne retourne PAS d'erreur ici !
        // Pourquoi ? Parce que certains endpoints sont PUBLICS (/api/auth/**).
        // C'est Spring Security (dans SecurityConfig) qui décidera plus tard
        // si l'endpoint nécessitait une authentification ou non.
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return; // ← Sort de la méthode immédiatement
        }

        // ============================================================
        // ÉTAPE 3 : Extraire le token pur
        // ============================================================
        // "Bearer eyJhbGciOi..." → on coupe les 7 premiers caractères ("Bearer ")
        //  0123456
        // pour ne garder que "eyJhbGciOi..."
        final String jwt = authHeader.substring(7);

        // ============================================================
        // ÉTAPE 4 : Extraire l'email depuis le token
        // ============================================================
        // jwtService.extractUsername() décode le payload du JWT et retourne
        // le claim "sub" (subject). Si le token est malformé ou la signature
        // est invalide, une exception est levée → la requête échoue.
        final String userEmail = jwtService.extractUsername(jwt);

        // ============================================================
        // ÉTAPE 5 : Authentifier l'utilisateur (si pas déjà fait)
        // ============================================================
        // Deux conditions :
        // a) On a bien extrait un email du token
        // b) L'utilisateur n'est PAS déjà authentifié dans cette requête
        //    (SecurityContextHolder.getContext().getAuthentication() == null)
        //    → Évite de refaire tout le travail si un autre filtre a déjà authentifié
        if (userEmail != null
                && SecurityContextHolder.getContext().getAuthentication() == null) {

            // ÉTAPE 5a : Charger l'utilisateur depuis notre repository
            // userDetailsService a été défini dans ApplicationConfig :
            // il appelle InMemoryUserRepository.findByEmail(email)
            UserDetails userDetails =
                    this.userDetailsService.loadUserByUsername(userEmail);

            // ÉTAPE 5b : Vérifier que le token est valide
            // (email correspond + token non expiré)
            if (jwtService.isTokenValid(jwt, userDetails)) {

                // ÉTAPE 5c : Créer un objet Authentication
                // UsernamePasswordAuthenticationToken est utilisé ici SANS mot de passe
                // (le 2ème argument est null) car on a déjà prouvé l'identité via le JWT.
                // Le 3ème argument contient les rôles/permissions de l'utilisateur.
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                                userDetails,                  // Principal : QUI est l'utilisateur
                                null,                         // Credentials : null (pas besoin du mdp)
                                userDetails.getAuthorities()  // Authorities : ses rôles/permissions
                        );

                // ÉTAPE 5d : Attacher les détails de la requête HTTP
                // (adresse IP, session ID, etc. — utile pour l'audit/logging)
                authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request)
                );

                // ÉTAPE 5e : Placer l'authentification dans le SecurityContextHolder
                // C'est L'ACTION CLÉ. Après cette ligne, Spring Security considère
                // que l'utilisateur EST authentifié pour cette requête.
                // Tous les filtres suivants et le contrôleur pourront accéder
                // à l'identité de l'utilisateur via :
                //   SecurityContextHolder.getContext().getAuthentication()
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
            // Si le token est invalide → on ne fait rien.
            // Le SecurityContextHolder reste vide → Spring Security considérera
            // l'utilisateur comme NON authentifié → 403 si l'endpoint est protégé.
        }

        // ============================================================
        // ÉTAPE 6 : Passer au filtre suivant dans la chaîne
        // ============================================================
        // TOUJOURS appeler filterChain.doFilter() à la fin !
        // Sans ça, la requête serait "bloquée" dans notre filtre
        // et ne parviendrait jamais au contrôleur.
        filterChain.doFilter(request, response);
    }
}
```

---

#### `config/ApplicationConfig.java`

Cette classe est la **fabrique de beans** de sécurité. Elle crée et configure les composants que Spring Security utilise en interne.

```mermaid
graph LR
    AC[ApplicationConfig] -->|"crée"| UDS["UserDetailsService<br/>(lambda qui appelle<br/>InMemoryUserRepository)"]
    AC -->|"crée"| PE["PasswordEncoder<br/>(BCryptPasswordEncoder)"]
    AC -->|"crée"| AP["AuthenticationProvider<br/>(DaoAuthenticationProvider)"]
    AC -->|"crée"| AM["AuthenticationManager"]

    AP -->|"utilise"| UDS
    AP -->|"utilise"| PE

    style AC fill:#9C27B0,color:#fff
    style UDS fill:#4CAF50,color:#fff
    style PE fill:#FF9800,color:#fff
    style AP fill:#2196F3,color:#fff
    style AM fill:#F44336,color:#fff
```

```java
package com.example.doitnow.config;

import com.example.doitnow.repository.InMemoryUserRepository;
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

// @Configuration : Indique à Spring que cette classe contient des définitions de beans.
// Les méthodes annotées @Bean seront appelées par Spring AU DÉMARRAGE de l'application
// pour créer les objets et les mettre dans son "conteneur" (ApplicationContext).
@Configuration
@RequiredArgsConstructor
public class ApplicationConfig {

    // Injecté automatiquement par Spring (car @Repository sur InMemoryUserRepository)
    private final InMemoryUserRepository userRepository;

    // ========================
    //    BEAN 1 : UserDetailsService
    // ========================
    // POURQUOI ce bean ?
    // Spring Security a besoin de savoir COMMENT charger un utilisateur
    // à partir de son "username". C'est le contrat UserDetailsService.
    //
    // COMMENT ça marche ?
    // UserDetailsService est une interface fonctionnelle (une seule méthode :
    // loadUserByUsername). On peut donc l'implémenter avec un lambda.
    //
    // Ce lambda sera appelé à deux moments :
    // 1. Lors du LOGIN → par le DaoAuthenticationProvider
    // 2. Lors d'une REQUÊTE PROTÉGÉE → par le JwtAuthenticationFilter
    @Bean
    public UserDetailsService userDetailsService() {
        // Ce lambda est équivalent à :
        // new UserDetailsService() {
        //     @Override
        //     public UserDetails loadUserByUsername(String username) {
        //         return userRepository.findByEmail(username)
        //             .orElseThrow(() -> new UsernameNotFoundException("..."));
        //     }
        // };
        return username -> userRepository.findByEmail(username)
                .orElseThrow(() ->
                        new UsernameNotFoundException("Utilisateur non trouvé"));
        // UsernameNotFoundException est capturée par Spring Security
        // → renvoie automatiquement une erreur 401 (Unauthorized) au client.
    }

    // ========================
    //    BEAN 2 : AuthenticationProvider
    // ========================
    // POURQUOI ce bean ?
    // Le provider est le composant qui effectue CONCRÈTEMENT la vérification
    // "email + mot de passe" lors du login. Il relie deux choses :
    //   - Le UserDetailsService (pour trouver l'utilisateur)
    //   - Le PasswordEncoder (pour comparer les mots de passe)
    //
    // DaoAuthenticationProvider est l'implémentation standard de Spring Security
    // pour l'authentification basée sur une "base de données" (ou tout repository).
    @Bean
    public AuthenticationProvider authenticationProvider() {
        // Depuis Spring Security 6.x, on passe le UserDetailsService
        // directement au constructeur (anciennement : setUserDetailsService()).
        DaoAuthenticationProvider authProvider =
                new DaoAuthenticationProvider(userDetailsService());
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
        // Quand authenticate() est appelé sur ce provider, il :
        // 1. Appelle userDetailsService.loadUserByUsername(email) → récupère le User
        // 2. Appelle passwordEncoder.matches(mdp_clair, user.getPassword()) → compare
        // 3. Si matches() retourne false → lève BadCredentialsException
    }

    // ========================
    //    BEAN 3 : AuthenticationManager
    // ========================
    // POURQUOI ce bean ?
    // L'AuthenticationManager est le point d'entrée de l'authentification.
    // C'est lui que notre AuthenticationService appelle avec :
    //   authenticationManager.authenticate(new UsernamePasswordAuthenticationToken(...))
    //
    // Il délègue ensuite au(x) AuthenticationProvider(s) configuré(s).
    // Spring Boot configure automatiquement la liaison entre les deux grâce
    // à AuthenticationConfiguration.
    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration config
    ) throws Exception {
        return config.getAuthenticationManager();
        // config.getAuthenticationManager() retourne un manager pré-configuré
        // qui connaît notre authenticationProvider() grâce au bean défini ci-dessus.
    }

    // ========================
    //    BEAN 4 : PasswordEncoder
    // ========================
    // POURQUOI BCrypt ?
    // - Il génère un "salt" (sel) ALÉATOIRE pour chaque mot de passe
    //   → deux utilisateurs avec le même mdp auront des hash DIFFÉRENTS
    // - Il est volontairement LENT (paramétrable via le "cost factor")
    //   → une attaque par force brute prend beaucoup plus de temps
    // - C'est le standard de l'industrie depuis plus de 20 ans
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
        // Le constructeur par défaut utilise un cost factor de 10.
        // Chaque +1 double le temps de calcul :
        //   cost 10 → ~100ms par hash
        //   cost 12 → ~400ms par hash
        //   cost 14 → ~1600ms par hash
    }
}
```

---

#### `config/SecurityConfig.java` (le cœur de la configuration)

Cette classe définit **qui a le droit d'accéder à quoi**. C'est la politique de sécurité de l'application.

```mermaid
graph TD
    REQ[Requête HTTP entrante] --> CSRF{Filtre CSRF}
    CSRF -->|"Désactivé<br/>(car JWT, pas cookies)"| JWT_FILTER["JwtAuthenticationFilter<br/>(notre filtre personnalisé)"]
    JWT_FILTER -->|"Token valide ?"| AUTH{Filtre d'autorisation}

    AUTH -->|"/api/auth/** ?"| PUBLIC["Accès libre<br/>(permitAll)"]
    AUTH -->|"Autre endpoint ?"| CHECK{"Utilisateur<br/>authentifié ?"}
    CHECK -->|"Oui<br/>(SecurityContextHolder non vide)"| CONTROLLER["Contrôleur<br/>(traite la requête)"]
    CHECK -->|"Non<br/>(SecurityContextHolder vide)"| DENIED["403 Forbidden"]

    style PUBLIC fill:#4CAF50,color:#fff
    style CONTROLLER fill:#4CAF50,color:#fff
    style DENIED fill:#F44336,color:#fff
```

```java
package com.example.doitnow.config;

import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
// @EnableWebSecurity : Active la configuration personnalisée de Spring Security.
// SANS cette annotation, Spring utilise sa configuration par défaut
// (formulaire de login, page 401 basique, etc.). AVEC, on prend le contrôle total.
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    // Notre filtre JWT personnalisé (créé plus haut)
    private final JwtAuthenticationFilter jwtAuthFilter;
    // Le provider qui vérifie email+mdp (créé dans ApplicationConfig)
    private final AuthenticationProvider authenticationProvider;

    // Ce bean définit les RÈGLES DE SÉCURITÉ de l'application.
    // C'est ici qu'on configure :
    // - Quels endpoints sont publics ou protégés
    // - Comment gérer les sessions
    // - Où insérer notre filtre JWT dans la chaîne
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                // --------------------------------------------------------
                // 1. Désactiver la protection CSRF
                // --------------------------------------------------------
                // CSRF (Cross-Site Request Forgery) protège contre une attaque
                // où un site malveillant force votre navigateur à envoyer une requête
                // vers notre API en utilisant vos cookies de session.
                //
                // POURQUOI la désactiver ?
                // Parce qu'on utilise des JWT, pas des cookies de session.
                // Le client doit MANUELLEMENT ajouter le header "Authorization"
                // → un site malveillant ne peut pas le faire à votre insu.
                // → CSRF est donc inutile et on le désactive.
                .csrf(AbstractHttpConfigurer::disable)
                // AbstractHttpConfigurer::disable est une "method reference".
                // C'est équivalent à : .csrf(csrf -> csrf.disable())

                // --------------------------------------------------------
                // 2. Définir les règles d'accès aux endpoints
                // --------------------------------------------------------
                .authorizeHttpRequests(auth -> auth
                        // Les endpoints d'authentification sont PUBLICS.
                        // "/api/auth/**" = tout ce qui commence par /api/auth/
                        // → /api/auth/register et /api/auth/login sont accessibles sans token.
                        .requestMatchers("/api/auth/**").permitAll()

                        // TOUS les autres endpoints nécessitent une authentification.
                        // Si le SecurityContextHolder est vide → 403 Forbidden.
                        .anyRequest().authenticated()
                )
                // L'ORDRE COMPTE ! Si on mettait .anyRequest().authenticated()
                // AVANT .requestMatchers("/api/auth/**").permitAll(),
                // la première règle "attraperait" tout et /api/auth serait aussi protégé.

                // --------------------------------------------------------
                // 3. Politique de session : STATELESS
                // --------------------------------------------------------
                // On dit à Spring : "Ne crée JAMAIS de session HTTP."
                // Chaque requête est indépendante et doit contenir son propre JWT.
                // C'est le principe REST : le serveur ne stocke aucun état.
                //
                // PIÈGE : Sans cette ligne, Spring créerait une session après
                // la première authentification réussie. Votre API "fonctionnerait"
                // en test, mais ce serait en réalité de l'auth par session, pas par JWT.
                .sessionManagement(sess ->
                        sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

                // --------------------------------------------------------
                // 4. Enregistrer notre AuthenticationProvider
                // --------------------------------------------------------
                // C'est le DaoAuthenticationProvider créé dans ApplicationConfig.
                // Il sera utilisé par AuthenticationManager lors du login.
                .authenticationProvider(authenticationProvider)

                // --------------------------------------------------------
                // 5. Insérer notre filtre JWT AVANT le filtre standard
                // --------------------------------------------------------
                // addFilterBefore(A, B) signifie : "exécute A AVANT B dans la chaîne".
                // UsernamePasswordAuthenticationFilter est le filtre par défaut de Spring
                // qui gère l'auth par formulaire. On veut que notre filtre JWT passe AVANT
                // pour qu'il ait déjà rempli le SecurityContextHolder si le token est valide.
                .addFilterBefore(jwtAuthFilter,
                        UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

---

#### `controller/AuthenticationController.java`

```java
package com.example.doitnow.controller;

import com.example.doitnow.dto.auth.AuthenticationRequest;
import com.example.doitnow.dto.auth.AuthenticationResponse;
import com.example.doitnow.dto.auth.RegisterRequest;
import com.example.doitnow.service.AuthenticationService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

// @RestController = @Controller + @ResponseBody
// Signifie que chaque méthode retourne directement du JSON (pas une vue HTML).
@RestController
// @RequestMapping("/api/auth") : Préfixe commun à toutes les routes de ce contrôleur.
// Les endpoints seront donc : /api/auth/register et /api/auth/login
// POURQUOI "/api/auth" ?
// C'est ce chemin qu'on a déclaré comme "public" dans SecurityConfig :
//   .requestMatchers("/api/auth/**").permitAll()
// → Ces endpoints sont accessibles SANS token JWT.
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthenticationController {

    // Le contrôleur est VOLONTAIREMENT simple : il ne contient AUCUNE logique métier.
    // Il se contente de :
    // 1. Recevoir la requête HTTP (désérialisation JSON → DTO)
    // 2. Appeler le service approprié
    // 3. Retourner la réponse (DTO → sérialisation JSON)
    // C'est le principe de la "couche mince" (Thin Controller).
    private final AuthenticationService authenticationService;

    // POST /api/auth/register
    // @RequestBody : Spring désérialise automatiquement le JSON du body
    // en objet RegisterRequest. Exemple :
    //   {"email": "user@example.com", "password": "password123"}
    //   → RegisterRequest(email="user@example.com", password="password123")
    @PostMapping("/register")
    public ResponseEntity<AuthenticationResponse> register(
            @RequestBody RegisterRequest request
    ) {
        // ResponseEntity.ok() crée une réponse HTTP 200 avec le body fourni.
        // Le AuthenticationResponse sera sérialisé en JSON :
        //   {"token": "eyJhbGciOi..."}
        return ResponseEntity.ok(authenticationService.register(request));
    }

    // POST /api/auth/login
    // Même structure que register. La différence est dans le service :
    // register() crée un utilisateur, authenticate() vérifie les identifiants.
    @PostMapping("/login")
    public ResponseEntity<AuthenticationResponse> authenticate(
            @RequestBody AuthenticationRequest request
    ) {
        return ResponseEntity.ok(authenticationService.authenticate(request));
    }
}
```

> **Récapitulatif – Qui fait quoi ?**
>
> | Classe                                      | Rôle                                                     |
> |---------------------------------------------|----------------------------------------------------------|
> | `User`                                      | Modèle utilisateur implémentant `UserDetails`            |
> | `RegisterRequest` / `AuthenticationRequest` | DTOs pour les données entrantes                          |
> | `AuthenticationResponse`                    | DTO contenant le token JWT retourné                      |
> | `InMemoryUserRepository`                    | Stockage en mémoire des utilisateurs                     |
> | `JwtService`                                | Génération, extraction des claims, validation des JWT    |
> | `AuthenticationService`                     | Logique métier d'inscription et connexion                |
> | `JwtAuthenticationFilter`                   | Filtre qui intercepte chaque requête pour valider le JWT |
> | `ApplicationConfig`                         | Configuration des beans Spring Security                  |
> | `SecurityConfig`                            | Règles de sécurité HTTP (endpoints publics/protégés)     |
> | `AuthenticationController`                  | Endpoints REST `/register` et `/login`                   |

---

## Auto-évaluation

<tabs>
<tab title="Questions">

<h3>Questions ouvertes</h3>

1.  Pourquoi désactive-t-on la protection CSRF et la gestion de session (`STATELESS`) lorsqu'on utilise des JWT ?
2.  Décrivez le rôle du header `Authorization` et le format de sa valeur dans un flux JWT.

<h3>Questions à choix multiple</h3>

3. Où les informations non sensibles sur l'utilisateur (comme son email ou ses rôles) sont-elles stockées dans un JWT ?
    * a) Header
    * b) Payload
    * c) Signature
    * d) Uniquement sur le serveur

4. Quel est le principal objectif de la signature d'un JWT ?
    * a) Chiffrer les données du payload pour qu'elles restent secrètes.
    * b) Compresser le token pour qu'il soit plus petit.
    * c) Garantir l'intégrité du token (s'assurer qu'il n'a pas été modifié).
    * d) Stocker le mot de passe de l'utilisateur.

5. Quelle interface de Spring Security doit-on implémenter pour indiquer comment charger un utilisateur à partir de son
   nom d'utilisateur ?
    * a) `AuthenticationProvider`
    * b) `PasswordEncoder`
    * c) `JwtService`
    * d) `UserDetailsService`

</tab>
<tab title="Corrections">
<h3>Réponses aux questions ouvertes</h3>
<ol>
<li>
<ul>
<li>
<strong>CSRF (Cross-Site Request Forgery) :</strong> Cette protection est conçue pour les applications web "stateful" qui utilisent des cookies de session. L'attaque consiste à forcer un utilisateur authentifié à soumettre une requête à son insu. Avec les JWT, le token n'est pas envoyé automatiquement par le navigateur comme un cookie ; il doit être ajouté manuellement à chaque requête par le code client (JavaScript). Cela rend les attaques CSRF traditionnelles inefficaces.
</li>
<li>
<strong>STATELESS :</strong> Le principe même des JWT est de rendre la communication sans état. Toutes les informations nécessaires à l'authentification sont dans le token lui-même. Le serveur n'a donc pas besoin de créer et de maintenir une session. Forcer la politique à STATELESS garantit ce comportement et améliore la scalabilité.
</li>
</ul>
</li>
<li>
Le header <code>Authorization</code> est le header HTTP standard utilisé pour transporter les informations d'authentification. Dans le cadre d'un flux JWT, sa valeur doit respecter le format <strong><code>Bearer &lt;token&gt;</code></strong>. Le mot-clé "Bearer" indique que le porteur de ce token a le droit d'accéder à la ressource. Il est suivi d'un espace, puis du token JWT lui-même.
</li>
</ol>
<h3>Réponses aux QCM</h3>
<ol start="3">
<li>
<p>
b) Payload
</p>
</li>
<li>
<p>
c) Garantir l'intégrité du token (s'assurer qu'il n'a pas été modifié).
</p>
</li>
<li>
<p>
d) <code>UserDetailsService</code>
</p>
</li>
</ol>
</tab>
</tabs>

---

## Conclusion

C'est un énorme jalon que vous venez de franchir ! La sécurité est souvent perçue comme un sujet intimidant, mais vous
avez réussi à mettre en place un système d'authentification moderne et standard de l'industrie. Votre API est maintenant
capable de gérer des utilisateurs, de les authentifier et de protéger ses ressources.

Vous avez manipulé des concepts clés comme les filtres de sécurité, le contexte de sécurité, et le hachage de mot de
passe, qui sont fondamentaux pour tout développeur back-end.

Notre application est maintenant structurée, robuste et sécurisée. Il ne lui manque qu'une seule chose pour être
complète : une vraie persistance des données. Dans le dernier module, nous allons abandonner notre stockage en mémoire
et connecter notre application à une base de données MongoDB, la pièce finale de notre puzzle.

## Questions Techniques pour l'Examen CDA

1. **Qu'est-ce que le hachage de mot de passe et pourquoi BCrypt est-il un bon choix ?**
   > Le hachage est un processus unidirectionnel qui transforme une chaîne de caractères (le mot de passe) en une chaîne
   de longueur fixe (le hash). Il est impossible de retrouver le mot de passe original à partir du hash. On stocke le
   hash, pas le mot de passe. BCrypt est un bon choix car c'est un algorithme de hachage "adaptatif". Il intègre un "
   salt" (une chaîne aléatoire unique pour chaque mot de passe) pour se prémunir contre les attaques par "rainbow
   tables", et son "coût" de calcul peut être augmenté au fil du temps pour résister à l'augmentation de la puissance de
   calcul des ordinateurs.

2. **Expliquez le rôle du `SecurityContextHolder` dans Spring Security.**
   > Le `SecurityContextHolder` est un objet global à l'application (généralement associé au thread de la requête) qui
   stocke les informations de sécurité de la requête en cours. C'est là que notre `JwtAuthenticationFilter` place
   l'objet `Authentication` (contenant les détails de l'utilisateur authentifié) après avoir validé un token. Le reste
   de l'application (y compris les mécanismes d'autorisation) peut alors consulter ce contexte pour savoir qui est
   l'utilisateur actuel et quels sont ses droits.

3. **Qu'est-ce qu'un filtre dans le contexte de Spring Security ?**
   > Un filtre est un composant qui intercepte les requêtes HTTP avant qu'elles n'atteignent le `DispatcherServlet` et
   les contrôleurs. Spring Security utilise une chaîne de filtres (`FilterChain`) pour appliquer ses différentes
   logiques de sécurité (gestion de session, authentification, autorisation, etc.). Notre `JwtAuthenticationFilter` est
   un filtre personnalisé que nous insérons dans cette chaîne pour gérer spécifiquement la validation des tokens JWT.

4. **Quelle est la principale vulnérabilité si l'on stocke un JWT dans le `localStorage` du navigateur ?**
   > La principale vulnérabilité est l'attaque XSS (Cross-Site Scripting). Si un attaquant parvient à injecter du code
   JavaScript malveillant dans le site, ce code pourra lire le contenu du `localStorage` et voler le token JWT. Une fois
   le token volé, l'attaquant peut l'utiliser pour usurper l'identité de l'utilisateur. Une alternative plus sécurisée (
   mais plus complexe) est de stocker le token dans un cookie `HttpOnly`, qui n'est pas accessible par JavaScript.

## Suggestions de Projets pour Pratiquer

1. **Sécuriser l'API "Liste de Courses" (Intermédiaire)**
    * **Description :** Reprenez le projet "Liste de Courses" et ajoutez-y la sécurité.
    * **Piste Technique :** Implémentez le flux complet d'authentification JWT. Associez chaque `ShoppingItem` à un
      `User`. Modifiez le `TaskService` pour que `findAll` ne retourne que les articles de l'utilisateur authentifié.
      Ajoutez une vérification dans `update` et `delete` pour s'assurer que l'utilisateur ne modifie que ses propres
      articles.

2. **Gestion des Rôles (Avancé)**
    * **Description :** Étendez le système de sécurité pour inclure des rôles (ex: `USER`, `ADMIN`).
    * **Piste Technique :**
        1. Ajoutez une énumération `Role` et une collection de rôles à votre entité `User`.
        2. Incluez les rôles de l'utilisateur dans les "claims" du JWT lors de sa génération.
        3. Modifiez le `JwtAuthenticationFilter` pour extraire ces rôles et les ajouter aux `authorities` de l'objet
           `Authentication`.
        4. Utilisez les annotations `@PreAuthorize("hasRole('ADMIN')")` ou la configuration dans le
           `SecurityFilterChain` (`.requestMatchers("/api/admin/**").hasRole("ADMIN")`) pour restreindre l'accès à
           certains endpoints aux administrateurs uniquement.