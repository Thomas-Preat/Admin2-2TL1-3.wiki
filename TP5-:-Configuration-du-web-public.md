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

**Le fichier de conf - nginx.conf**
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
Ce fichier de configuration Nginx définit deux sites web distincts en utilisant le virtual hosting.

Le premier site est accessible via le domaine [www.l1-3.ephec-ti.be](http://www.l1-3.ephec-ti.be/). Son contenu est stocké dans le répertoire /var/www/html/www, et la page d'accueil est index.html. De plus, ce site prend en charge les fichiers PHP grâce à FastCGI, qui redirige les requêtes vers le service php:9000.

Le second site correspond au sous-domaine blog.l1-3.ephec-ti.be. Il sert son contenu depuis le répertoire /var/www/html/blog et utilise également index.html comme page d'accueil.

Côté journalisation, un format de logs personnalisé est défini. Chaque entrée commence par le nom de l’hôte ([$host]), ce qui permet d’identifier facilement le site concerné. Les logs enregistrent aussi l’adresse IP du client, l’horodatage, le code HTTP, la requête effectuée et le nombre d’octets envoyés. Ces informations sont envoyées vers la sortie standard (/dev/stdout).

**Voici les creesn qui prouvent le bon fonctionnement**
![tp5admin](https://github.com/user-attachments/assets/867b8a3f-5e84-448c-a9d9-1c75dc623289)

![image](https://github.com/user-attachments/assets/328701a5-e63d-491b-95ee-5cd216c4591c)

**Voici un screenshot des logs**

![tp5logs](https://github.com/user-attachments/assets/7a2883e3-2518-4fbe-a7fd-388f4798fb64)



# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  