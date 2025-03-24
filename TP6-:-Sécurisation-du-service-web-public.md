Noms des auteurs : PREAT Thomas, Valcke Tristan, SABACEAG Denis
Date de réalisation : 23/032025

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur.  

Tout d'abord pour la configuration du serveur, sous les conseils de PA, nous avons modifier le fichier jail.local de fail2ban pour ( dans la partie sshd ) mettre ```systemd```dans backend, ce qui permet de faire fonctionner le systeme correctement après l'avoir lancé avec ```sudo systemctl start fail2ban```

![image](https://github.com/user-attachments/assets/483e57e2-c8cf-4ea9-b132-36e9d6dc5814)

![image](https://github.com/user-attachments/assets/40f9e500-a892-4e18-bbdc-a920a90d42f8)

Ensuite nous avons fait un rapide check du tp3 pour vérifier que tout était bien mis en place.

Pour continuer nous avons rechercher les éventuelles mises à jour à faire et tout était déjà à jour.

Pour finir nous avons changé l'image de nginx que nous utilisions car nous avions mis latest. Nous l'avons changée pour ```stable``` dans le ```compose.yml```.


# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  
- Etablissez une procédure de validation de l'isolation de la base de données.  

Nous avons modifié le fichier ```compose.yml``` . Nginx est maintenant uniquement dans ```dmz_net``` et ne peut donc pas parler avec la db directement. Php est dans les réseaux ```dmz_net``` et ```db_net``` il peut donc communiquer avec nginx et la db. Quand à la db, elle est dans ```db_net``` et n'est accessible que par php.

On lance les maj avec ```docker compose down``` puis ```docker compose up```

Pour tester la connectivité on a ping ```docker exec -it nginx ping php``` ,```docker exec -it php ping db``` ,```docker exec -it nginx ping db```. Les deux premiers fonctionnent mais le 3eme le vois pas db donc ```unreachable```

## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées
- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 
## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.

Pour backup la db, nous avons tapé la commande ```$ docker exec <container-name> mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD"'  > /some/path/on/your/host/all-databases.sql ```, cette commande va effectuer une sauvegarde complète de la db directement à l'intérieur du container docker.

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

Pour accéder aux logs du container, on tape la commande ```docker logs -f <container-name>``` (cheznous le container name = mariadb

 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  
Nous n'avons pas fait de screenchot pendant le tp mais nous avons gardé cette étape dans un dossier ```autosigned_certificate``` dans le dossier web

![image](https://github.com/user-attachments/assets/de8b7db1-38ca-4331-8d87-50a24277890d)


{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

Le navigateur indique que le site n'est pas réellement sécurisé car malgré le certificat, on ne sait pas vers ou/qui le trafic est redirigé

![tp6partcertif](https://github.com/user-attachments/assets/b69c4134-c9eb-480a-ac77-8c7d3c1a4566)


### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  

``` bash
events {}

http {
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                                   '"$request" $body_bytes_sent';

    access_log /dev/stdout log_per_virtualhost;

    ssl_certificate /etc/letsencrypt/live/l1-3.ephec-ti.be/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/l1-3.ephec-ti.be/privkey.pem;


    server {
        listen 80;
        server_name www.l1-3.ephec-ti.be.;
        return 301 https://$host$request_uri;
        }


    server {
        listen 80;
        server_name blog.l1-3.ephec-ti.be.;
        return 301 https://$host$request_uri;
        }


    server {
        listen 443 ssl;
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
        listen 443 ssl;
        server_name blog.l1-3.ephec-ti.be;
        index index.html;
        root /var/www/html/blog;
    }
}
```

## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?
>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur

Après avoir tapé les commandes du tp, tout fonctionne, le site n'affiche plus le 'message de méfiance'

![Capture d'écran 2025-03-23 202135](https://github.com/user-attachments/assets/f12ab0ba-a053-4328-84b4-aa5d8a2081e6)


>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 

Il ne trouvait pas le blog, on a ajouté dans le ngnix.conf pour rediriger le trafic
```bash
    server {
        listen 80;
        server_name blog.l1-3.ephec-ti.be.;
        return 301 https://$host$request_uri;
        }
```

![image](https://github.com/user-attachments/assets/ac1873ab-901c-44d5-b2fc-35034ae58311)


## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 

Après avoir tapé la commande ```certbot certonly --manual --preferred-challenges=dns --email \<votre email\> --agree-tos -d \*.lx-y.ephec-ti.be``` avec les bons arguments, le bot nous demande des infos telles que l'adresse mail, le pays, la ville ,le FQDN... Un fois ca validé, le bot nous donne un token à placer dans la fichier de zone.
