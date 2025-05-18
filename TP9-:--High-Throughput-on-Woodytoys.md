# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build`ne convient pas dans le contexte Docker Swarm. 
- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

<img src="../img/woody_base.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>



## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 
- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 
- Documentez votre campagne de mesure


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 
>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))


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