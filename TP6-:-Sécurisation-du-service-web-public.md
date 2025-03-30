Noms des auteurs : PREAT Thomas, Valcke Tristan, SABACEAG Denis
Date de réalisation : 23/032025

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur.  

La première étape a été de configurer le fichier jail.local de Fail2Ban, en suivant les conseils de PA. Nous avons modifié la configuration de sshd en remplaçant le backend par systemd, ce qui permet de garantir une gestion correcte des processus Fail2Ban après le démarrage du service avec la commande ```sudo systemctl start fail2ban```

![image](https://github.com/user-attachments/assets/72434c1b-9524-4664-8032-d861e633e267)

![image](https://github.com/user-attachments/assets/40f9e500-a892-4e18-bbdc-a920a90d42f8)

Ensuite, nous avons effectué un rapide contrôle sur le TP3 pour vérifier que toutes les configurations nécessaires étaient en place.

Nous avons aussi vérifié les mises à jour disponibles, tout était déjà à jour, ce qui a permis de garantir que notre serveur dispose des derniers patchs de sécurité.

Enfin, pour améliorer la sécurité de notre environnement Docker, nous avons modifié l'image de Nginx utilisée dans le fichier ```compose.yml```. Plutôt que d'utiliser l'image latest, nous avons opté pour une version stable.


# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  
- Etablissez une procédure de validation de l'isolation de la base de données.  

Afin d’isoler la base de données, nous avons ajusté la configuration du fichier ```compose.yml```. Nous avons placé Nginx dans le réseau ```dmz_net``` pour qu'il ne puisse pas accéder directement à la base de données. Le serveur PHP se trouve sur les réseaux ```dmz_net``` et ```db_net```, ce qui lui permet de communiquer avec Nginx et la base de données. Quant à la base de données, elle est exclusivement accessible par PHP, étant confinée dans le réseau ```db_net```.

Pour appliquer ces modifications, nous avons redémarré les services Docker avec les commandes suivantes :

```docker compose down``` puis ```docker compose up```

Pour tester la connectivité on a ping ```docker exec -it nginx ping php``` ,```docker exec -it php ping db``` ,```docker exec -it nginx ping db```. Les deux premiers pings ont fonctionné, prouvant la connectivité entre Nginx et PHP, ainsi qu'entre PHP et la base de données. Le troisième ping a échoué, car Nginx ne peut pas accéder à la base de données, ce qui confirme l'isolation.

## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées
- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 

Pour définir un nouvel utilisateur dans le SGBD MariaDB et limiter ses accès, nous utilisons les deux instructions suivantes :
``` bash
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```
Ici, nous créons un utilisateur appelé wt-user qui se connecte depuis l’hôte php, avec le mot de passe wt-pwd. Ce nouvel utilisateur n’aura que des privilèges en lecture sur la base de données woodytoys, limités à la table Products.

L’utilisateur wt-user doit uniquement pouvoir se connecter depuis le conteneur PHP. Pour ça, nous spécifions l’hôte comme étant php, ce qui restreint l’accès à ce conteneur.

De plus, pour que le nom php soit correctement résolu par MariaDB, il faut autoriser la résolution de noms dans la configuration MariaDB. Cela se fait en modifiant le fichier de configuration de MariaDB : 
``` bash
[mariadb]
disable-skip-name-resolve=1
```
Nous avons accordé à l’utilisateur wt-user uniquement le privilège SELECT sur la table Products de la base de données woodytoys. Cela permet à l'utilisateur d’effectuer des requêtes en lecture pour afficher la liste des produits, sans possibilité d'effectuer d’autres opérations

Pour valider que l'utilisateur wt-user a bien les privilèges appropriés et qu'il ne peut pas effectuer d'opérations non autorisées, nous pouvons exécuter les tests suivants :

1. Se connecter à la base de données avec wt-user et essayer d'effectuer une requête SELECT sur la table Products : ```SELECT * FROM Products;``` 
2. Essayer d'effectuer un ```insert``` ou un ```update```. Ces opérations devraient êtres refusées

## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.

Nous avons utilisé la commande suivante pour effectuer un backup complet de la base de données : ```docker exec <container-name> mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD" > /some/path/on/your/host/all-databases.sql ```

Cette commande effectue une sauvegarde complète de la base de données en utilisant l'outil ```mariadb-dump``` et en la stockant dans un fichier sur l'hôte Docker.


## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

Pour accéder aux logs du container, on tape la commande ```docker logs -f <container-name>``` (cheznous le container name = mariadb)

 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  
Nous n'avons pas fait de screenchot pendant le tp mais nous avons gardé cette étape dans un dossier ```autosigned_certificate``` dans le dossier web

![image](https://github.com/user-attachments/assets/de8b7db1-38ca-4331-8d87-50a24277890d)


{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

Le navigateur affiche un avertissement indiquant que le site n'est pas sécurisé. Bien que nous ayons généré un certificat, il s'agit d'un certificat auto-signé, ce qui signifie qu'il n'a pas été vérifié par une autorité de certification de confiance. Le trafic peut donc être redirigé sans garantie d'intégrité ou de sécurité.

![tp6partcertif](https://github.com/user-attachments/assets/b69c4134-c9eb-480a-ac77-8c7d3c1a4566)

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  

Nous avons configuré Nginx pour forcer l'accès sécurisé à notre site en redirigeant automatiquement les requêtes HTTP vers HTTPS. Pour cela, nous avons utilisé une redirection 301 dans le fichier de configuration Nginx, ce qui garantit que toute tentative d'accès via HTTP est redirigée vers la version HTTPS.

Nous avons ensuite ajouté les certificats SSL de Let's Encrypt dans la configuration Nginx pour sécuriser les échanges. Pour les pages PHP, nous avons configuré Nginx pour les traiter via fastcgi_pass, afin qu'elles soient également servies en toute sécurité.

Après avoir appliqué ces modifications, nous avons vérifié que le site redirigeait bien vers HTTPS et que le certificat SSL était valide, ce qui a confirmé que la configuration était correcte.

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

Oui, après avoir tapé les commandes du tp, tout fonctionne, le site n'affiche plus le 'message de méfiance'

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


> tp réécris en partie avec ChatGPT