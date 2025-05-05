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

## Réponses aux questions

- Comment changer le type d'un node? 
- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 
- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 
- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys
