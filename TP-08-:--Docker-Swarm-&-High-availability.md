# Lien vers la video des TP 8 à 10

[Cliquez ici pour acceder à la video](https://www.youtube.com/watch?v=VdseJhva9jM)

N'oubliez pas de monter la qualite visuelle de la video sur youtube afin de lire plus facilement ce qui se trouve sur la capture d'écran

# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement.

Notre structure actuelle est composée de 3 dossiers: ```dns```, ```mail``` et ```web```. Nous ajoutons à présent un nouveau dossier nommé ```swarm8```, qui contiendra deux fichiers : une page```HTML``` et un ```Dockerfile```. Une fois cesfichiers créés, nous construisons l'image avec cette commande : ```docker build -t tvalcke/nginx-custom:1.0 .```. tvalcke étant le nom de compte Docker Hub de Tristan. 
Nous testons ensuite l’image localement avec les commandes ci-dessous :

```bash
docker run -d -p 8080:80 tvalcke/nginx-custom:1.0
curl http://localhost:8080
```

Pour vérifier que cela fonctionne bien, nous vérifions le site dans le navigateur et nous faisons un ```curl``` depuis une autre machine, celui-ci s'affiche bien

![Capture d'écran 2025-05-05 171007](https://github.com/user-attachments/assets/219864ec-6d4d-46f8-a3a8-9178c85deef8)

![image](https://github.com/user-attachments/assets/c420cdc7-70f8-4690-82d4-e0bb175bc8ff)


La prochaine étape consiste à pousser notre image sur docker Hub. Il faut se connecter depuis le vps avec la commande ```docker login -u tvalcke``` puis pousser l'image avec la commande ```docker push tvalcke/nginx-custom:1.0 ```

Nous vérifions que l'image à bien été pousée depuis le VPS de Denis en faisant un ```pull``` de l'image puis un ```curl```

![Capture d'écran 2025-05-05 171830](https://github.com/user-attachments/assets/72e1cf43-6295-470c-92c9-c3c3bec44fbb)


# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

Le swarm sera mis en place sur deux vps, Le vps de Tristan ( sera eppellé vTris dans le rapport ) sera le manager et celui de Denis (vDenis) sera un worker. Nous avons mis en place un service web-swarm basé sur une image Nginx personnalisée stockée sur DockerHub.

Sur vTris, nous executons la commande ```docker swarm init``` pour initialiser le cluster swarm. cette commande génère un token de join. Sur vDenis la commande ```docker swarm join --token <token_fournit_par_vTris> <ip_vTris>:2377``` permet de s'identifier en tant que worker. Pour vérifier le bon fonctionnement de ses commandes, il faut taper la commande ```docker node ls``` sur Vtris. Cetet commande renvoie bien deux noeuds. 

![Capture d'écran 2025-05-05 182351](https://github.com/user-attachments/assets/97e81b56-a917-4432-88b2-759b8b3b856b)

Pour déployer le service web-swarm, nous entrons la commande suivante sur vTris: ```docker service create --name web-swarm -p 8080:80 --replicas 2 tvalcke/nginx-custom:1.0 ```. Le service est déployé avec deux replicas sur le cluster et nous notons que les containers sont répartis automatiquement entre vTris et vDenis

Nous pouvons en conclure que swarm distribue automatiquement les containers entre les noeuds disponibles

Pour le scaling, nous entrons la commande ```docker service scale web-swarm=3```. Un troisième container est lancé automatiquement et la charge de travail est toujours répartie automatiquement. 

Nous mettons ensuite à jour le service avec une nouvelle page HTML et on la push sur Docker Hub avec les commandes suivantes:
```bash
docker build -t tvalcke/nginx-custom:2.0 .
docker push tvalcke/nginx-custom:2.0

docker service update --image tvalcke/nginx-custom:2.0 web-swarm
```
Swarm met à jour les containers un à un

![Capture d'écran 2025-05-05 182843](https://github.com/user-attachments/assets/40db7ddf-6e1e-40a0-982c-37f81e8f9be9)

Pour finir, la résilience, sur vdenis nous entrons la commande ```sudo systemctl stop docker```. Nous observons que Swarm détecte la perte du noeud et redéploie les containers manquants sur un autre noeud actif, ici vTris. Nous pouvons observer ça avec la commande ```docker service ps web-swarm```. Docker Swarm garantit la haute disponibilité du service même en cas de panne d’un des noeuds.

![image](https://github.com/user-attachments/assets/9ebd9e74-21b5-43ad-b619-e9aacb7c7761)


## Réponses aux questions

- Comment changer le type d'un node? 

Le type ne peut être changé que depuis le manager. Pour passer de worker à manager, on utilise la commande ```docker node promote <nom_du_node>``` et pour passer de manager en worker on utilise ```docker node demote <nom_du_node>```

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 

     * docker node ls (voir qui est dans le cluster)
     * docker node inspect (voir les containers et statuts d’un nœud)
     * docker node promote/demote (changer les rôles)

- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?

Avec la commande ```docker service ps <nom_service>```, celle-ci affiche les réplicas, leurs états, leur noeud d'exécution et leur ID de container

- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 

Le port est ouvert sur tous les noeuds grâce au routage interne même si le container n'y tourne pas.

- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

Swarm détecte que le noeud est indisponible, si un container tournait dessu il est automatiquement relancé sur un autre noeud. On peut stopper un noeud avec ```sudo systemctl stop docker```

# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

Le but ici est de permettre à notre nom de domaine de renvoyer vers plusieurs adresses IP pour répartir la charge et/ou assurer une redondance via DNS Round Robin

Ici nous travaillons sur vTris.

Nous éditons le fichier de zone pour y ajouter deux ressources record web - un sur l'ip du vTris et un sur l'ip du vdenis : ( il faudrta ensuite recharger la zone )
``` bash
web    IN A    54.36.183.216    ; IP de vTris (manager)
web    IN A    54.36.181.106     ; IP de vDenis (worker)
```
Nous vérifions le bon fonctionnement avec un ```dig``` depuis une machine extérieure:

![image](https://github.com/user-attachments/assets/0d21740d-ff1a-441e-9f9d-f5de1bb2d518)

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys
