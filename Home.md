En informatique, une **base de données** (souvent abrégée **BDD**) est un **ensemble organisé et structuré d'informations numériques** stockées électroniquement afin d'être facilement consultées, ajoutées, modifiées ou supprimées par des programmes ou des utilisateurs. Pour aller plus loin sur le fonctionnement et l'intérêt de ces systèmes, vous pouvez consulter le [cours sur les bases de données d'OpenClassrooms](https://openclassrooms.com).

### Base de données vs SGBD : quelle différence ?

On confond souvent les deux, mais ce sont deux briques complémentaires :

* **La base de données** est le « contenant » où résident les données (utilisateurs, produits, commandes, historiques…).
* **Le SGBD** (*Système de Gestion de Base de Données*, comme **PostgreSQL**, **MySQL**, **Oracle Database** ou **MongoDB**) est le **logiciel moteur** qui fait l'intermédiaire entre vos applications et les données. Il gère l'accès simultané de plusieurs utilisateurs, la sécurité, les sauvegardes, l'indexation pour aller vite et la fiabilité des opérations (souvent via des transactions **ACID** ou le langage **SQL**).

### Les grands types de bases de données

| **Type** | **Comment ça s'organise** | **Exemples courants** | **Quand l'utiliser** |
| :--- | :--- | :--- | :--- |
| **Relationnelles (SQL)** | Des tables reliées entre elles (lignes et colonnes) avec des règles strictes. | PostgreSQL, MySQL, SQL Server, Oracle | Données très structurées où la cohérence compte (comptabilité, banque, gestion de stocks, e-commerce). |
| **Non relationnelles (NoSQL)** | Documents (JSON), paires clé-valeur, colonnes larges ou graphes, plus souples sur la structure. | MongoDB, Redis, Cassandra, Neo4j | Données variées ou évolutives, fort trafic, cache rapide, réseaux ou recommandations. |
| **Spécialisées** | Optimisées pour un format précis : séries temporelles, données géographiques, vecteurs (IA), cloud ou distribuées. | TimescaleDB, PostGIS, bases vectorielles | Capteurs IoT, cartes/géolocalisation, recherche sémantique / IA, gros volumes répartis sur plusieurs machines. |

### Pourquoi ne pas tout mettre dans un simple fichier ou tableur ?

Dès que plusieurs personnes ou applications travaillent en même temps sur de gros volumes d'informations, un simple fichier atteint vite ses limites : risques de conflits d'écriture, lenteurs de recherche, manque de contrôle des droits d'accès et difficultés à garantir que deux opérations liées (comme débiter un compte et créditer un autre) se passent proprement. Une base de données centralise, sécurise et fiabilise tout cela.

