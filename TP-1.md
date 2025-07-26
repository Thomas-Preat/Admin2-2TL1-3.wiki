
Noms des auteurs :  PREAT Thomas, Valcke Tristan, SABACEAG Denis
Date de réalisation : 02/16/2025


# 1. Premier container

## 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Lorsque nous exécutons la commande `docker run hello-world`, Docker cherche d'abord localement l'image hello-world. Ne la trouvant pas, il la télécharge depuis le Docker Hub. Ensuite, Docker crée un container à partir de cette image et lance un programme qui affiche un message explicatif sur le fonctionnement de Docker.

## 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
### 1. Quel est son identifiant ?

e2c3d2f2b9c3 (hash aléatoire)

### 2. Quel est son nom ?

nostalgic_cori (nom également aléatoire)

### 3. Quel est son état ?

Exited

### 4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?

hello-world. Oui, elle est téléchargée depuis le Docker Hub

### 5. Quelle commande le container a-t-il exécuté?

hello-world

### 6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique ?

Oui, les informations peuvent etre trouvée dans "Containers/Apps"

## 1.3. Les images 

### 1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 
* REPOSITORY (Nom image)
* TAG (Version Image)
* IMAGE ID (Identifiant)
* CREATED (Date Création)
* SIZE (Taille)
### 2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique. 
L'interface grahique présente les memes informations, un peu plus visuellement. La plus grosse différence se trouve dans la présentation 
### 3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 
`docker image rm <IMAGE ID>` ou `docker rmi <IMAGE ID>`

# 2. Utiliser un container

## 2.1. Interagir avec un container

### 1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

Le ```i``` nous permet de garder l'entrée standard pour envoyer des commandes. Le ```t``` va allouer un terminal

### 2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

La commande ici est ```Bash```, ça va lancer un shelle interactif dans le conteneur Ubuntu. Cela permet d'exécuter les commandes comme sur une vraie machine

### 3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 

Le processus ```Bash``` à le PID 1 car c'est le premier processus lancé. Nous avons aussi le processus ```ps aux``` que nous avons utiliser pour voir la liste des processus. Son PID est 8

### 4. Avec quel utilisateur êtes-vous loggé? 

root

### 5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

Oui il y a accès, le fichier du résolveur se trouve dans /etc/resolv.conf. Le DNS utilisé est ```192.168.252.2```

## 2.2. Inspecter un container


### 1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

En tapant ```ip a``` dans le container, nous pouvons voir que l'ip est ```172.17.0.2``` et elle est sur l'eth0

### 2.  Votre container a-t'il des **ports** ouverts?  

Il n'y a rien, que ce soit en regardant depuis l'intérieur avec ```netstat``` ou de l'extérieur avec ```docker port```

![image](https://github.com/user-attachments/assets/bcb57ba0-7e6e-41cf-90c4-effb566dbf9a)


## 2.3. Faire tourner un service dans un container

- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 


# 3. Construire des images

## 3.1. Figer un container 


## 3.2. Créer une image sur base d'un Dockerfile


# Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
## 4.1. Démarrer un serveur Web Apache


## 4.2. Lancer un résolveur Bind dans un container Docker

### 1. Quelle configuration avez-vous effectuée au niveau des ports ? 
### 2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

## 4.3. Container avec script Python

