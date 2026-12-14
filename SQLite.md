SQLite est un **moteur de base de données relationnelle léger, embarqué et sans serveur** (*serverless*), fourni sous forme de bibliothèque écrite en C. Contrairement à des systèmes comme PostgreSQL ou MySQL qui tournent comme un service séparé sur un serveur, SQLite s'intègre directement à l'intérieur de votre application et stocke l'intégralité de la base (tables, index, données) dans **un seul fichier** sur le disque (ou en mémoire vive). Vous pouvez consulter les spécifications officielles et les guides sur la [documentation SQLite](https://sqlite.org).

### Comment ça fonctionne ?

* **Architecture embarquée :** votre programme appelle directement les fonctions de la bibliothèque SQLite pour lire et écrire les données, sans passer par un réseau ni configurer un serveur.
* **Un seul fichier portable :** toute la base tient dans un fichier unique (souvent en `.db` ou `.sqlite`), facile à copier, déplacer, sauvegarder ou envoyer.
* **SQL et transactions ACID :** il utilise le langage SQL pour interroger les données et garantit la fiabilité des opérations via des transactions **ACID**.
* **Domaine public :** créé par D. Richard Hipp en 2000, son code est dans le domaine public, ce qui permet de l'utiliser gratuitement dans des projets personnels comme commerciaux.

### Usages courants vs limites

| **Aspect** | **Points forts (quand l'utiliser)** | **Limites (quand éviter)** |
| :--- | :--- | :--- |
| **Architecture** | Aucune installation serveur, démarrage instantané, très faible empreinte mémoire. | Pas adapté aux applications multi-utilisateurs distants via le réseau. |
| **Concurrence** | Très rapide en lecture et parfait pour un usage local, mobile ou mono-instance. | Les écritures simultanées sont sérialisées : moins adapté aux sites web à fort trafic d'écriture. |
| **Exemples d'usage** | Applications mobiles (Android, iOS), logiciels de bureau, navigateurs, scripts Python, IoT, prototypes. | Très gros volumes de données, gestion fine des droits utilisateurs ou réplication complexe. |
