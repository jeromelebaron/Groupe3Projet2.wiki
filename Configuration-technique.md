#Configuration technique pour la mise en route du projet.

##Dépôt git

- La version livrée en production est située sur la branche `master`.
- La dernière version stable en développement est la branche `develop`.
- Les fonctionnalités en cours de développement sont des branches adossées à la branche `develop`.

Les versions en production et en développement sont taguées avec des numéros de version.  
Il faut se rapporter à la page Home pour avoir la description des différents fonctionnalités ajoutées aux tags.

##Configuration GIT

L'outil GIT Flow est mis en place sur ce projet.  
Chaque nouvelle fonctionnalité est ajoutée à une branche `Feature`.  
Après avoir récupéré le dépôt, il faut activer la fonctionnalité Git Flow avec la configuration des branches par défaut.

##Environnement technique

- Java jdk 1.7
- Java JEE 6.0
- Serveur JBoss Community 7.1
- Technologies BackOffice
    - EJB 3.0
    - JPA 2.0
- Technologies FrontOffice
    - JSF 2.0
- Mysql 5.1
- Maven 3

##Mise en place du projet

- Récupérer les sources via un `clone` de l'url [URL dépot](https://github.com/jeromelebaron/Groupe3Projet2.git)
- Restaurer la base de données avec le dump situé dans `/Ressources`
- Importer les projets maven dans l'IDE
- Faire un `maven update` pour mettre à jour les projets importés et récupérer les dépendances
- Ajouter un serveur JBoss
- Modifier le fichier `standalone.xml` pour ajouter la dataSource nécessaire au lancement du projet : le `standalone.xml` d'exemple est dans `/Ressources`
- Ajouter le dossier `mysql` (il contient le connecteur mysql et la configuration), présent dans le dossier `/Ressources` du dépôt, dans votre serveur JBoss à l'emplacement `/modules/com` 
- Selon l'IDE, remettre en place les `Facets` JPA et JSF sur les projets `Data` et `WebDiy`
- Rétablir la configuration du `web.xml` (du projet `WebDiy`) modifiée par Eclipse par la configuration du dépôt
- Faire un `validate` sur les projets et à nouveau un `maven update`
- Si nécessaire modifier les droits d'accès à la base de données pour l'utilisateur configuré
- Déployer le projet `EAR` dans JBoss et le démarrer