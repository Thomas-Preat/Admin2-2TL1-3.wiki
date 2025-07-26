Noms des auteurs :  PREAT Thomas, Valcke Tristan, SABACEAG Denis
Date de réalisation : 22/03/2022

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site
- le Virtual Hosting
- la configuration des logs. 

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   

**Le fichier de conf - nginx.conf** illustre la mise en place d'un serveur web configuré pour héberger deux sites web distincts grâce au virtual hosting

```bash
events {}

http {
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                                   '"$request" $body_bytes_sent';

    access_log /dev/stdout log_per_virtualhost;

    server {
        listen 80;
        server_name www.l1-3.ephec-ti.be;
        index index.html;
        root /var/www/html/www;
        location ~* \.php$ {
                fastcgi_pass php:9000;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                }
        }
    server {
        listen 80;
        server_name blog.l1-3.ephec-ti.be;
        index index.html;
        root /var/www/html/blog;
    }
}
```
Ce fichier de configuration Nginx permet de gérer deux sites web distincts en utilisant la fonctionnalité de virtual hosting.

Le premier site est accessible via le domaine [www.l1-3.ephec-ti.be](http://www.l1-3.ephec-ti.be/). Son contenu se trouve dans le dossier /var/www/html/www, et la page d'accueil par défaut est index.html. Ce site prend également en charge les fichiers PHP grâce à FastCGI, qui redirige les requêtes PHP vers le service php:9000, permettant ainsi l'exécution des scripts dynamiques.

Le second site est hébergé sous le sous-domaine blog.l1-3.ephec-ti.be. Il sert son contenu depuis le répertoire /var/www/html/blog, et utilise également index.html comme page d'accueil.

Pour la journalisation, un format personnalisé a été mis en place. Chaque entrée de log commence par le nom du site ([$host]), ce qui permet d’identifier rapidement quel site a généré la requête. En plus de cela, les logs contiennent des informations utiles comme l’adresse IP du visiteur ($remote_addr), l’horodatage local de la requête ($time_local), le code de statut HTTP retourné par le serveur ($status), la requête effectuée ($request), ainsi que la quantité de données envoyées dans la réponse ($body_bytes_sent). Toutes ces informations sont envoyées vers la sortie standard (/dev/stdout), ce qui permet de suivre en temps réel les activités des sites et de faciliter la gestion des accès.

**Voici les screenshots qui prouvent le bon fonctionnement**

![tp5admin](https://github.com/user-attachments/assets/867b8a3f-5e84-448c-a9d9-1c75dc623289)

![image](https://github.com/user-attachments/assets/328701a5-e63d-491b-95ee-5cd216c4591c)

**Voici un screenshot des logs**

![tp5logs](https://github.com/user-attachments/assets/7a2883e3-2518-4fbe-a7fd-388f4798fb64)


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  

Pour mettre en place un site web dynamique, il y a plusieurs étapes. La première consites à mettre en place une database. Dans le cadre de nos TP's nous utiliseront mariaDB. 

Pour mettre en place cette db il faut d'abord démarrer un container mariaDB avec la commande ```docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb ```. On installe ensuite le client avec ```mysql -h <IP du container mariaDB> -u root -p```.

Une fois ces commandes entrées il faut ajouter du contenu à notre DB. Pour cela, il faut se connecter au serveur MySQL avec la commande précédente et créer la DB avec ```CREATE DATABASE woodytoys;```. Cette commande effectuée, il convient de sortir du container et de créer un fichier .sql dans le vps pour y mettre les commandes sql pour envoyer ce contenu sur le flux stdin du serveur mariaDB avec la commande ```mysql -h <IP du container MariaDB> -u root -pmypass < woodytoys.sql```.

On peut vérifier le bon fonctionnement en rentrant une nouvelle fois dans le container en tapant une commande comme ```show tables;``` ou ```select * from products``` . Tout est ok; il y a bien un retour avec la table créée et les produits.


La deuxième étape consiste à créer un fichier PHP permettant de récupérer et d'afficher les données de notre db

Il faut créer un sous répertoire pour tous les fichiers du container php et y ajouter un nouveau Dockerfile. Puis il faut ajouter un fichier ```products.php``` dans le dossier contenant les fichiers ".html". Il faut ensuite changer la configuration nginx pour modifier le virtualhost et indiquer ce qu'il faut faire avec les fichiers ".php", à savoir, le transmettre au protocole FastCGI au container php.

Nous avons vérifié que notre script PHP fonctionnait correctement en accédant à ```www.l1-3.ephec-ti.be/products.php```. Tout était ok et la page affichait bien les produits comme demandé dans le fichier .sql

Nous avons testé la connexion à la base de données en modifiant le fichier products.php. Nous y avons ajouté une requête SQL simple (SELECT * FROM product;) et affiché les résultats sous forme de tableau HTML.

Lors de nos tests, nous avons rencontré un problème de connexion à la base de données. Après quelques recherches et une aide précieuse de P-A, nous avons compris qu’un simple redémarrage du container MariaDB suffisait à régler le souci après une modification dans la db.

Voici le fichier compose permettant de lancer les containers.

**fichier compose.yml**
```bash
services:
  web:
    image: nginx:stable
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./conf/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./html:/var/www/html:ro
    container_name: web

  php:
    build: php
    volumes:
      - ./html/www:/var/www/html/www
    container_name: php

  mariadb:
    image: mariadb:11.1
    volumes:
      - ./db/sql:/docker-entrypoint-initdb.d/

    environment:
      - MARIADB_ROOT_PASSWORD=mypass
    container_name: mariadb
```
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
Pour vérifier le bon fonctionnement du site, nous l'avons testé sur une page web. Au départ, cela ne fonctionnait pas en raison d'un problème avec la base de données. Après une longue réflexion, nous avons réalisé qu'il était nécessaire de redémarrer la base de données après chaque modification, sans quoi les changements n’étaient pas pris en compte. Une fois le redémarrage du conteneur effectué, tout a fonctionné correctement.

- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu.

1. Validation de la base de données MariaDB

Pour commencer, il faut vérifier que la db était accessible. On accède à la db avec les commandes
```bash
docker exec -it mariadb bash
mysql -u root -p
```
Puis, une fois à l'intérieur il faut vérifier que la db était bien créée avec ses données avec 
```bash
SHOW DATABASES;
USE nom_de_la_base;
SHOW TABLES;
DESCRIBE product;
```

2. Validation du serveur PHP avec Nginx

Ensuite, il faut vérifier que le serveur PHP fonctionne correctement en lien avec Nginx. Nous avons ouvert le site via notre navigateur à l'URL de notre VPS pour tester la connexion. On voit que php va bien chercher les données et les affichent sur la page /products

![425773756-b090e6d9-e684-4cfb-887f-bb4ca6c11671](https://github.com/user-attachments/assets/ce19bd4d-7754-4344-9f6f-945dda846be1)

3. Validation des logs Docker

Pour finir, nous avons vérifié les logs des services. Nous avons utilisé cette commande pour afficher les logs de tous les services Docker et vérifier s'il n'y avait pas d'erreurs ```docker compose logs ```

- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  

Le déploiement de notre environnement a été effectué en utilisant Docker Compose pour simplifier la gestion des services liés à notre application. Voici un aperçu du fichier compose.yml que nous avons utilisé pour configurer les services :

**fichier compose.yml**
```bash
services:
  web:
    image: nginx:stable
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./conf/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./html:/var/www/html:ro
    container_name: web

  php:
    build: php
    volumes:
      - ./html/www:/var/www/html/www
    container_name: php

  mariadb:
    image: mariadb:11.1
    volumes:
      - ./db/sql:/docker-entrypoint-initdb.d/

    environment:
      - MARIADB_ROOT_PASSWORD=mypass
    container_name: mariadb
```

On démarre les services docker et on vérifie l'état des containers avec ```docker compose up``` et ```docker ps```

![image](https://github.com/user-attachments/assets/c3347e70-151e-4fed-9627-4a08e9255318)

Nous avons testé la connexion au site web en ouvrant l'URL correspondante dans notre navigateur

Tous les services ont été correctement déployés et validés :

Le serveur Nginx a correctement servi les fichiers HTML et PHP.

Le serveur PHP a bien interagi avec la base de données MariaDB, permettant d'afficher les données dynamiques.

La base de données MariaDB était bien accessible, et les données ont été affichées correctement dans le site web.

Le déploiement Docker Compose a été réussi et tout fonctionne comme prévu. Tous les services nécessaires au fonctionnement de l'application web dynamique sont en place, et les tests de validation ont confirmé leur bon fonctionnement.


> Certaines parties du rapport on été réécrites avec chatGPT