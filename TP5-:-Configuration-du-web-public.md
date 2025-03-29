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

> partie étoffée avec chatGPT

**Voici les creenshots qui prouvent le bon fonctionnement**

![tp5admin](https://github.com/user-attachments/assets/867b8a3f-5e84-448c-a9d9-1c75dc623289)

![image](https://github.com/user-attachments/assets/328701a5-e63d-491b-95ee-5cd216c4591c)

**Voici un screenshot des logs**

![tp5logs](https://github.com/user-attachments/assets/7a2883e3-2518-4fbe-a7fd-388f4798fb64)


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
Tout d'abord, ona mis en place la db en installant mariadb-client et en y ajoutant la table product. Ensuite on a écrit le fichier ```php```, le ```compose.yml```. 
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
Pour vérifier que cela fonctionne bien, on teste le site sur une page web. Au début ca ne fonctionnait pas, nous avions un problème avec la db. Après une longue réfléxion pour avons vu qu'il fallait en fait redémarrer la db après chaque changement sinon elle ne les prenaient pas en compte. Une fois le redémarrage du container effectué ca a fonctionné

- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu.

![image](https://github.com/user-attachments/assets/b090e6d9-e684-4cfb-887f-bb4ca6c11671)
 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  

On a démarré les services avec ```docker compose up``` puis, on peut vérifier les logs directement dans la console

![image](https://github.com/user-attachments/assets/442fcd2f-4b92-4040-bb44-58ebde2cf3da)


![image](https://github.com/user-attachments/assets/2006928c-c621-49fb-9491-a9d3fde4e800)


**Certaines parties du rapport on été réécrites avec chatGPT**