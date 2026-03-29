# Module 8 : MongoDB Avancé -- Modélisation, Requêtes et Données Réelles

## Introduction

Notre application DoItNow fonctionne et persiste les données dans
MongoDB. C'est une excellente nouvelle. Mais soyons honnêtes : elle
ressemble encore à un prototype. En production, on ne retourne pas
10 000 tâches d'un coup, on ne mélange pas les tâches de tous les
utilisateurs, et on veut savoir *quand* chaque tâche a été créée ou
modifiée.

Imaginez un garde-manger dans une cuisine professionnelle. Jusqu'à
présent, nous avons simplement branché le réfrigérateur (MongoDB) et
jeté tous les ingrédients en vrac à l'intérieur. Les conserves de
Pierre sont mélangées avec celles de Marie, rien n'est daté, et quand
on ouvre la porte, tout tombe d'un coup. Aucun chef digne de ce nom ne
travaillerait dans ces conditions. Un vrai garde-manger professionnel
est organisé : chaque étagère est attribuée à un cuisinier, chaque
produit porte une étiquette avec sa date de réception, et quand on
cherche quelque chose, on ne vide pas toute l'armoire -- on consulte
un index.

C'est exactement ce que nous allons faire dans ce module. Nous allons
transformer notre application de prototype en solution
« production-ready ». Nous allons lier chaque tâche à son
propriétaire pour que les données soient isolées entre utilisateurs.
Nous allons enrichir notre modèle avec des priorités, des tags et des
dates d'échéance. Nous allons tracer automatiquement les dates de
création et de modification. Nous allons écrire des requêtes MongoDB
avancées, paginer les résultats pour éviter de surcharger le réseau,
et construire un tableau de bord statistique avec des agrégations.
Enfin, nous allons pré-remplir la base avec des données de
démonstration et gérer proprement les erreurs spécifiques à MongoDB.

Dans le monde professionnel, ces compétences font la différence entre
un développeur junior qui livre un prototype et un développeur
confirmé qui livre une application déployable. Les recruteurs et les
jurys d'examen CDA s'attendent à ce que vous sachiez isoler les
données entre utilisateurs, paginer les résultats, et écrire des
requêtes qui dépassent le simple CRUD. Ce module couvre ces attentes
de manière progressive et concrète.

## Objectifs du module

Au terme de ce module vous serez capable de :

* **Associer** des documents entre eux par référence (`userId` dans
  `Task`) et filtrer les données par propriétaire pour isoler les
  tâches de chaque utilisateur.
* **Modéliser** des données NoSQL en utilisant des documents embarqués,
  des enums et des listes pour enrichir le modèle `Task`.
* **Auditer** automatiquement les dates de création et de modification
  avec Spring Data Auditing (`@CreatedDate`, `@LastModifiedDate`).
* **Écrire** des requêtes MongoDB personnalisées avec l'annotation
  `@Query` pour des recherches full-text et des filtres complexes.
* **Paginer et trier** les résultats avec `Pageable` et `Page<T>` pour
  éviter de surcharger le serveur et le client.
* **Utiliser** `MongoTemplate` pour exécuter des agrégations et
  construire un tableau de bord statistique.
