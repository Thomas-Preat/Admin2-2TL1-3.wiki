# Lien vers la video des TP 8 à 10

[Cliquez ici pour acceder à la video](https://www.youtube.com/watch?v=VdseJhva9jM)

N'oubliez pas de monter la qualite visuelle de la video sur youtube afin de lire plus facilement ce qui se trouve sur la capture d'écran

# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build`ne convient pas dans le contexte Docker Swarm. 

La directive build ne convient pas evec le swarm car swarm nécéssite des images déjà construites et hébergées sur un registre accessible pour garantir la cohérence des noeuds
- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 
Pour adapter le service à Docker swarm, nous avons remplacé le ```build``` par ```image:``` dans le ```docker-compose.yml``` pour utiliser les images pré-construites. Le déploiement se fait avec ```docker stack deploy -c docker-compose.yml cacamaca```. Pour finir, pour ajuster le nombre de réplicas d'un service, on utilise al commande ```docker service scale cacamaca nom_du_service = nombre_de_réplicas```

- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 

Le sleep ralentis chaque réponse. Quand un trafic important est simulé sur le reverse proxy, les requêtes sont plus lentes à être traités, cela affaiblit les performances.

- Documentez votre campagne de mesure

Avec un seul serveur nos performances étaient limitées, malheureusement nous n'avons pas pensé à faire de capture d'écran à ce moment. ensuite nous avons augmenté le nombre de serveurs et constatons l'impact positif du scaling horizontal sur dans Docker Swarm. Nous avons mis entre 3 et 5 réplicas par service mais nous constatons que le gain de performance entre 3 et 5 est minime

![image](https://github.com/user-attachments/assets/7905a31f-b197-486c-8b92-56b96c0ee989)


![time2](https://github.com/user-attachments/assets/49d198a5-35e7-4ecf-940f-00550f1ae935)


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

L’augmentation du nombre de réplicas ne permet pas une augmentation des perfomances.

* La latence du sleep ne se résoud pas en augmentant le nombre de réplicas car celle-ci est liée au code

* La 'saturation' du reverse-proxy ne change pas non plus car même avec plusieurs reverse-proxys, chacun tourne avec la saturation 

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

* Healthchecks - Mettre en place des vérifications régulières de l’état de l’API permet de s’assurer que seules les instances qui fonctionnent bien reçoivent du trafic. Ça évite que des conteneurs en panne ralentissent tout le service.

* Placement constraints : En définissant où les services doivent tourner, on peut par exemple réserver un nœud uniquement pour la base de données. Ça évite qu’elle soit en concurrence avec d’autres services 'gourmands', ce qui améliore ses performances.

# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis

Pour mettre en place redis, nous ajoutons les lignes suivantes dans le fichier compose:
```bash
  redis:
    image: redis:8.0.0
    ports:
      - "6379:6379"
```

Ensuite nous modifions le fichier ```main.py``` pour importer redis avec ```import redis``` et nous décommentons la ligne ```redis_db = redis.Redis(host='redis', port=6379, db=0)```. Pour finir nous modifions la fonction ```get last product``` pour qu'elle utilise redis.

- Documentez les mesures de performances obtenues après cette modification. 
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

Les performances montrent que lorsque le produit n'est pas encore dans la cache le temps de réponse est de 15 sec. Lorsque le dernier produit est dans la cache, le temps diminue drastiquement et passe en dessous d'une seconde

```bash
--2025-05-19 09:14:32--  http://l1-3.ephec-ti.be/api/products/last
Resolving l1-3.ephec-ti.be (l1-3.ephec-ti.be)... 54.36.183.216
Connecting to l1-3.ephec-ti.be (l1-3.ephec-ti.be)|54.36.183.216|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 98 [application/json]
Saving to: ‘last’

last                    100%[=============================>]      98  --.-KB/s    in 0s      

2025-05-19 09:14:47 (8.55 MB/s) - ‘last’ saved [98/98]


real    0m15.125s
user    0m0.004s
sys    0m0.005s
```

```bash
--2025-05-19 09:14:49--  http://l1-3.ephec-ti.be/api/products/last
Resolving l1-3.ephec-ti.be (l1-3.ephec-ti.be)... 54.36.183.216
Connecting to l1-3.ephec-ti.be (l1-3.ephec-ti.be)|54.36.183.216|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 101 [application/json]
Saving to: ‘last.1’

last.1                  100%[=============================>]     101  --.-KB/s    in 0s      

2025-05-19 09:14:49 (8.90 MB/s) - ‘last.1’ saved [101/101]


real    0m0.019s
user    0m0.000s
sys    0m0.008s
```

# 3. CDN
Cette partie nécéssite de partager des données personnelles et nous ne préférons pas la mettre en place mais nous complèteront le wiki de manière théorique à l'aide du tp et de quelques recherches 

- Documentez la mise en oeuvre du CDN dans le service Web

N'ayant pas accès à la gestion du sous-domaine principal il faudrait utiliser un enregistrement CNAME pour rediriger les ressources staiques vers un CDN. Cette solution permettrait d’externaliser la diffusion des contenus lourds, comme les images ou fichiers CSS/JS, via un fournisseur spécialisé.

Le processus commencerait par la création d’un compte chez Gcore et la configuration d’une ressource CDN dédiée à l’accélération des contenus statiques uniquement. Nous définirions un nom de domaine personnalisé qui servirait d’alias.

Dans la zone DNS, un enregistrement CNAME serait alors ajouté pour pointer vers l’adresse fournie par Gcore (une URL spécifique au CDN). Ce paramétrage permettrait aux requêtes concernant les ressources statiques d’être automatiquement redirigées vers le CDN.


- Documentez les mesures de performances obtenues après cette modification. 

Sans expérimentation pratique, il est difficile de fournir des mesures précises. Cependant, l’usage d’un CDN devrait, en théorie, réduire les temps de chargement des ressources statiques pour les utilisateurs finaux en rapprochant ces contenus géographiquement. Cela allègerait également la charge sur le serveur principal, améliorant ainsi la réactivité globale du service web.

- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)

1. Redondance des bases de données
La redondance consiste à dupliquer la base de données sur plusieurs serveurs. les requêtes pourront alorss être réparties entre ces différentes copies pour alléger le travail d'une seule db.
* avantages : 
    * Répartition de la charge
    * Meilleure disponibilité 
* inconvénients
    * complexité dans la gestion de la synchronisation des serveurs 
   
2. Optimisation des requêtes et des index
Le principe est de revoir la structure et les requêtes SQL pour les rendre plus efficaces
* avantages : 
    * Amélioration du temps de réponse
    * Réduction de la charge serveur en diminuant le coût des requêtes.
* inconvénients
    * Besoin de bonnes connnaissances en db et sql au risque de faire l'effet inverse 