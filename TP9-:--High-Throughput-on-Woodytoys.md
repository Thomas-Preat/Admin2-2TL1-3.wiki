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

L’augmentation du nombre de réplicas a permis une amélioration notable des performances. Par exemple, le temps de réponse moyen est bien inférieur avec 5 réplicas qu'avec un seul

* La latence du sleep ne se résoud pas en augmentant le nombre de réplicas car celle-ci est liée au code

* La 'saturation' du reverse-proxy semble diminuer avec le nombre de réplicas

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

* Healthchecks - Mettre en place des vérifications régulières de l’état de l’API permet de s’assurer que seules les instances qui fonctionnent bien reçoivent du trafic. Ça évite que des conteneurs en panne ralentissent tout le service.

* Placement constraints : En définissant où les services doivent tourner, on peut par exemple réserver un nœud uniquement pour la base de données. Ça évite qu’elle soit en concurrence avec d’autres services 'gourmands', ce qui améliore ses performances.

# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

```bash
shared@vps-a2074ec9:~$ time wget http://vps-a2074ec9.vps.ovh.net/api/products/last
--2025-05-18 17:14:19--  http://vps-a2074ec9.vps.ovh.net/api/products/last
Resolving vps-a2074ec9.vps.ovh.net (vps-a2074ec9.vps.ovh.net)... 127.0.1.1
Connecting to vps-a2074ec9.vps.ovh.net (vps-a2074ec9.vps.ovh.net)|127.0.1.1|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 61 [text/html]
Saving to: ‘last’

last                                           100%[===================================================================================================>]      61  --.-KB/s    in 0s

2025-05-18 17:14:35 (3.89 MB/s) - ‘last’ saved [61/61]


real    0m15.098s
user    0m0.011s
sys     0m0.000s
```

```bash
real    0m0.098s
user    0m0.006s
sys     0m0.003s
```

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />