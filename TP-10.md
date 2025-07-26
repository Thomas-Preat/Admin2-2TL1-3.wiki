# 1. Micro-services

Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.  
- Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?
- Qu'avez-vous changé dans votre configuration nginx? 

Nous avons séparél'infrastructure monolithique de base en 3 services flask distincts : products pour la gestion des produits, orders pour les commandes et misc pour les autres opérations. Cela permet une meilleure séparation des responsabilités. L'api misc n'a pas besoin d'accès à la db

![Screenshot_20250519_134634_touchnotes](https://github.com/user-attachments/assets/1b643121-a0e1-4a09-9dda-c04d6de87ebc)

Pour passer à une architecture en microservices, nous avons dû adapter notre fichier docker-compose.yml afin de définir trois services distincts correspondant aux différentes parties de l’API. Chaque service dispose désormais de son propre répertoire, contenant un Dockerfile spécifique et uniquement les éléments nécessaires à son fonctionnement. Le code source initial a été réorganisé de manière à isoler les fonctionnalités dans les conteneurs appropriés, garantissant ainsi une séparation claire et un fonctionnement autonome de chaque service.

Une fois la refonte de l’API réalisée, nous avons ajusté la configuration du reverse proxy Nginx pour router les requêtes entrantes vers les conteneurs appropriés. Selon le type de requête (produits, commandes ou autres), le proxy redirige vers le service correspondant (products, orders ou misc), assurant ainsi une distribution cohérente du trafic entre les différents microservices.

```bash
location /api/products {
    proxy_pass http://products:5000;
    proxy_pass_request_headers on;
  }

  location ~ ^/api/orders {
    proxy_pass http://orders:5000;
  }

  location /api {
    proxy_pass http://misc:5000;
  }
```

Nous modifions le fichier default.conf dans le resverse proxy pour la location, ce qui permet de rediriger les requêtes




# 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma. 

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

![Screenshot_20250609_212445_TouchNotes](https://github.com/user-attachments/assets/c001dcc9-b01b-49ea-8d0a-f75d71c396bb)

La messagerie a été mise en place de la manière suivante : lors de la création d'une commande dans le fichier ```orders_api/main.py```, la fonction ```create_order()``` envoie un message contenant l'identifiant et le nom du produit.

Ce message est ensuite reçu par un worker, défini dans ```rabbitmq/main.py```. Ce dernier affiche le message dans la console et appelle la fonction ```process_order()``` de manière asynchrone, ce qui permet de traiter les commandes sans bloquer l'application principale.

Deux nouveaux conteneurs ont été ajoutés à l'infrastructure :
 
L’image officielle```rabbitmq:management```, qui permet de gérer RabbitMQ via une interface web.

Un conteneur worker Python, chargé d’écouter la file et de traiter les messages.

RabbitMQ joue ici un rôle central en assurant la communication asynchrone entre ```orders_api``` et le worker.

Pour constater l'amélioration des performances, nous avons utilisé la commande suivante :

```bash
time wget l1-3.ephec-ti.be:8081/api/order/do
```
Cette commande, lancée sur une API exposée, montre une réduction significative du temps de traitement. Le temps de réponse est passé de plusieurs secondes à quelques dixièmes de secondes, démontrant l'efficacité de la gestion asynchrone des commandes.

Malheureusement, en raison d'une défaillance des VPS, nous ne disposons pas des captures d'écran ni des mesures exactes prises pendant la réalisation du TP.

# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 
 - Expliquez votre procédure de validation de votre API Gateway. 

dans default.conf du reverse proxy nous avons ajouté ces lignes : 

```bash
limit_req_zone $binary_remote_addr zone=gateway:1m rate=2r/s;

limit_req zone=gateway;
limit_req_status 429;
```


La commande 
```bash
for i in {1..30}; do curl -o /dev/null -s -w "%{http_code}\n" http://l1-3.ephec-ti.be:8081/api/ping; done
``` 
Nous permet de vérifier le bon fonctionnement de l'API gateway, celle ci nous envoie une fois le code ```200``` qu iindique OK, ensuite, le code ```429``` nous est renvoyé en boucle. Le code d'état ```429``` en HTTP est renvoyé lorsque le nombre de requête est trop élevé dans un court laps de temps. Nous en concluons que la limitation de débit est bien configurée
 