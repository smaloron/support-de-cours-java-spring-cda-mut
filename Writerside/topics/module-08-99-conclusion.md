# Conclusion

Ce module a transformé votre application DoItNow d'un prototype
fonctionnel en une solution professionnelle prête pour la production.
Vous avez parcouru un chemin considérable : de l'isolation des données
entre utilisateurs jusqu'au tableau de bord statistique, en passant
par l'enrichissement du modèle, l'auditing automatique, les requêtes
avancées et la pagination.

Reprenons les objectifs annoncés en introduction et voyons comment
chaque partie du module vous a permis de les atteindre :

* **Associer des documents par référence** : dans la partie 1, vous
  avez ajouté le champ `userId` dans `Task` et filtré toutes les
  opérations CRUD dans le service pour isoler les données.
* **Modéliser des données NoSQL avec documents embarqués** : dans la
  partie 1 également, vous avez enrichi `Task` avec un enum
  `Priority`, une liste `tags` et une date `dueDate`, exploitant la
  flexibilité du modèle document de MongoDB.
* **Auditer automatiquement les dates** : dans la partie 2, vous avez
  activé `@EnableMongoAuditing` et utilisé `@CreatedDate` /
  `@LastModifiedDate` pour tracer automatiquement les dates de
  création et de modification.
* **Écrire des requêtes personnalisées** : dans la partie 2, vous
  avez utilisé `@Query` pour implémenter une recherche full-text sur
  le titre et la description avec les opérateurs `$or` et `$regex`.
* **Paginer et trier les résultats** : dans la partie 3, vous avez
  utilisé `Pageable`, `PageRequest` et `Page<T>` pour retourner des
  résultats paginés avec métadonnées de navigation.
* **Utiliser MongoTemplate pour les agrégations** : dans la partie 3,
  vous avez construit un tableau de bord statistique avec le pipeline
  d'agrégation `match` / `group` / `project`.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle annotation active l'auditing automatique des
dates dans Spring Data MongoDB ?

A. `@EnableAutoAuditing`
B. `@EnableMongoAuditing`
C. `@AuditMongo`
D. `@DateAudit`

**Question 2** : Dans `@Query("{ 'userId': ?0, 'completed': ?1 }")`,
que représente `?0` ?

A. La valeur `null`
B. Le champ `id` du document
C. Le premier paramètre de la méthode
D. Une valeur par défaut

**Question 3** : Quelle classe Spring permet d'exécuter des pipelines
d'agrégation MongoDB ?

A. `MongoRepository`
B. `MongoTemplate`
C. `MongoClient`
D. `AggregationService`

**Question 4** : Quel est le rôle de l'objet `Page<T>` retourné par
une requête paginée ?

A. Il contient uniquement les données de la page demandée.
B. Il contient toutes les données de la collection, réparties en pages.
C. Il contient les données de la page et des métadonnées de pagination
(total, nombre de pages, etc.).
D. Il contient un curseur pour charger la page suivante.

**Question 5** : Quel code HTTP est approprié pour signaler qu'un
enregistrement avec une valeur unique existe déjà ?

A. 400 Bad Request
B. 403 Forbidden
C. 409 Conflict
D. 422 Unprocessable Entity

### Questions ouvertes

**Question 1** : Expliquez la différence entre embarquer un document
et le référencer par ID dans MongoDB. Dans quels cas choisir l'un ou
l'autre ?

**Question 2** : Pourquoi est-il dangereux de retourner tous les
documents sans pagination dans une API de production ?

**Question 3** : Quelle est la différence entre une query method, une
requête `@Query` et l'utilisation de `MongoTemplate` ? Quand utiliser
chacune ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

L'annotation `@EnableMongoAuditing` s'ajoute sur la classe principale
de l'application (annotée `@SpringBootApplication`). Elle active le
mécanisme qui remplit automatiquement les champs annotés `@CreatedDate`
et `@LastModifiedDate` lors des opérations `save()`.

#### Réponse 2 : **C**

Dans la syntaxe `@Query`, les paramètres sont référencés par leur
position : `?0` correspond au premier paramètre de la méthode Java,
`?1` au deuxième, etc. C'est une convention propre à Spring Data
MongoDB.

#### Réponse 3 : **B**

`MongoTemplate` est l'outil bas niveau de Spring Data qui permet un
contrôle total sur les opérations MongoDB. Il permet notamment
d'exécuter des pipelines d'agrégation (`match`, `group`, `project`)
que `MongoRepository` ne supporte pas directement.

#### Réponse 4 : **C**

Un objet `Page<T>` contient à la fois le contenu de la page (les
données) et les métadonnées de pagination : nombre total d'éléments
(`totalElements`), nombre total de pages (`totalPages`), numéro de
la page actuelle (`number`), taille de la page (`size`), indicateurs
`first` et `last`.

#### Réponse 5 : **C**

Le code HTTP 409 Conflict indique que la requête ne peut pas être
traitée en raison d'un conflit avec l'état actuel de la ressource.
C'est le code sémantiquement approprié pour une violation de
contrainte d'unicité (comme un email déjà utilisé).

### Réponses aux questions ouvertes

#### Réponse 1

Embarquer signifie stocker un sous-document directement à l'intérieur
du document parent (par exemple, une liste de tags dans une tâche).
C'est adapté quand les données sont toujours lues avec le parent, n'ont
pas de cycle de vie propre, et ne grandissent pas de manière
incontrôlée. Référencer signifie stocker uniquement l'ID du document
lié (par exemple, un `userId` dans une tâche). C'est adapté quand le
document lié a son propre cycle de vie, est partagé entre plusieurs
documents, ou peut devenir volumineux. La règle du pouce : si les
données voyagent toujours ensemble, embarquez ; si elles vivent
indépendamment, référencez.

#### Réponse 2

Sans pagination, une requête peut retourner des milliers voire des
millions de documents. Cela consomme énormément de mémoire côté
serveur, génère des réponses JSON très volumineuses qui ralentissent
le réseau, et peut faire planter le client qui tente de tout afficher.
En production, c'est un vecteur potentiel de déni de service. La
pagination garantit que chaque requête retourne un volume de données
prévisible et maîtrisé, typiquement 10 à 50 éléments par page.

#### Réponse 3

Les query methods (convention de nommage comme `findByUserId`) sont
idéales pour des requêtes simples à une ou deux conditions. L'annotation
`@Query` permet d'écrire des requêtes MongoDB en JSON pour des cas plus
complexes impliquant des conditions `$or`, des expressions régulières
`$regex`, ou des projections. `MongoTemplate` est l'outil le plus
puissant : on l'utilise pour les agrégations (pipeline `match` /
`group` / `project`), les mises à jour partielles (`$set`, `$push`),
les requêtes construites dynamiquement, ou tout ce qui dépasse les
capacités de l'interface Repository.

## Conclusion du module

### Ce que vous avez appris

Vous maîtrisez maintenant les concepts avancés de MongoDB avec Spring
Data. Vous savez isoler les données entre utilisateurs en ajoutant une
référence `userId` et en filtrant systématiquement dans la couche
Service. Vous savez enrichir un modèle NoSQL avec des enums, des
listes embarquées et des dates d'échéance. Vous savez tracer
automatiquement les dates de création et de modification grâce à
l'auditing. Vous savez écrire des requêtes complexes avec `@Query`
quand les query methods atteignent leurs limites. Vous savez paginer
et trier les résultats pour garantir des performances stables. Et
vous savez utiliser `MongoTemplate` pour des agrégations avancées
comme un tableau de bord statistique.

Ces compétences couvrent directement les attentes du REAC pour le CCP 2
(concevoir et développer la persistance des données) et le CCP 1
(développer des composants métier avec logique de filtrage et isolation
des données).

### Aller plus loin

Pour approfondir ces sujets, vous pouvez explorer les index composés
de MongoDB (index sur plusieurs champs simultanément), le framework
d'agrégation avec des étapes plus avancées comme `$lookup` (équivalent
d'un JOIN), `$unwind` (décomposer une liste) et `$bucket`
(distribution par tranches). Vous pouvez aussi vous intéresser à Spring
Data REST qui expose automatiquement vos repositories en endpoints
REST, ou aux Change Streams de MongoDB qui permettent de réagir en
temps réel aux modifications des données.

### Conseils pour la pratique professionnelle

En entreprise, trois principes guideront votre travail avec MongoDB.
Premièrement, indexez les champs sur lesquels vous filtrez fréquemment :
un index oublié peut transformer une requête de 2 ms en une requête de
5 secondes sur une collection volumineuse. Deuxièmement, paginéz
systématiquement toutes les listes : ne faites jamais confiance au
client pour limiter le volume de données demandées. Troisièmement,
isolez les données au niveau du service, pas du controller : c'est une
règle métier qui doit être appliquée quel que soit le point d'entrée.

### Ressources complémentaires

* Documentation Spring Data MongoDB :
  https://docs.spring.io/spring-data/mongodb/reference/
* Documentation MongoDB sur les agrégations :
  https://www.mongodb.com/docs/manual/aggregation/
* Guide MongoDB sur la modélisation de données :
  https://www.mongodb.com/docs/manual/core/data-modeling-introduction/
* Tutoriel Baeldung sur Spring Data MongoDB :
  https://www.baeldung.com/spring-data-mongodb-tutorial
* Documentation Spring Boot Auditing :
  https://docs.spring.io/spring-data/commons/reference/auditing.html

### Mot de fin

Vous êtes passé d'un prototype fonctionnel à une application
véritablement professionnelle. Chaque fonctionnalité que vous avez
implémentée dans ce module -- l'isolation des données, la pagination,
les agrégations -- est exactement ce qu'on attend d'un développeur en
situation réelle. Vous êtes prêt à concevoir et développer la
persistance de n'importe quelle application. La suite du parcours vous
mènera vers le déploiement et les tests, mais les fondations que vous
avez posées sont solides.
