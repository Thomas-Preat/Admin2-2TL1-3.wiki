Noms des auteurs :  Tristan Valcke, Denis Sabaceag, Thomas Préat
Date de réalisation : 18/04/2025

# Introduction

Dans le cadre de ce TP7, nous avons procédé à la mise en place d’un service de messagerie électronique, en y intégrant des mécanismes de sécurité ainsi que des mesures d’authentification, notamment SPF, DKIM et DMARC.

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.

Tous les services se trouvent sur le VPS de Tristan. Nous nous rassemblons sur Teams ou dans une classe libre pour réaliser les tp.
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  

La première étape de la configuration du service mail consiste à définir un enregistrement de type MX dans la zone DNS : ```@ IN MX 10 mail.l1-3.ephec-ti.be.```. Il est également nécessaire de créer un enregistrement A pointant vers l’adresse IP de la machine assurant le rôle de serveur mail : ```mail IN A 54.36.183.216```. Enfin, la configuration de l’enregistrement PTR (reverse DNS) du VPS doit être réalisée au niveau du fournisseur d’hébergement.

Ensuite il faut récupérer les fichiers du serveur mail pour son container avec les commandes suivantes 
```bash
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"
```
Ces commandes permettent de télécharger le fichier compose.yaml, qui décrit la configuration du conteneur, ainsi que le fichier mailserver.env, utilisé pour définir plus précisément les variables d’environnement du service.

Dans le fichier .env il faut modifier la variable ```SSL_TYPE``` et la mettre à la valeur ```letsencrypt```. Pour les certificats, nous utiliseront les certificats certbots générés pour le web. Ceux ci seront montés dans le compose dans les volumes.

Une fois TLS configuré, on démarre le container avec un ```docker compose up```.

Lors du premier démarrage le serveur mail nous demande de configurer une adresse mail dans les deux minutes. Celle-ci se crée avec la commande ```docker exec -ti \<CONTAINER NAME\> setup email add user@example.com```. Il faut également créer unalias pour l'adresse postmaster avec cette commande ```docker exec -ti \<CONTAINER NAME\> setup email add user@example.com```.

Ensuite nous avons installé Thunderbird pour pouvoir nous connecter aux adresses créées.

- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 

Afin de vérifier la configuration du service mail, nous avons procédé à l’envoi de messages entre les deux adresses mail créées.

- Montrez le résultat de cette première évaluation du service mail avec MXToolbox.

Nous n'avons pas le résultat car nous faisont le rapport après avoir fini entièrement le tp 

### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 

les utilisateurs se trouvent dans une database

2. Quel est le format de mailbox utilisé?  

Le format utilisé est maildir, nous trouvons ca en rentrant dans le container avec ```docker exec``` et en tapant la commande ```grep mail_location /etc/dovecot/conf.d/10-mail.conf```



# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

L'enregistrement MX désigne mail.l1-3.ephec-ti.be comme serveur de messagerie et ce non possède un enregistrement A qui pointe vers l'IP 54.36.183.216

Documentez et commentez le résultat MXToolbox de cette étape.  

Nous n'avons pas le résultat car nous faisont le rapport après avoir fini entièrement le tp 

### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.