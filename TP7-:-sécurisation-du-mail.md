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

Nous n'avons pas le résultat car nous faisont le rapport après avoir fini entièrement le tp, nous mettrons les résultats en toute fin de rapport

### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 

les utilisateurs se trouvent dans une database

2. Quel est le format de mailbox utilisé?  

Le format utilisé est maildir, nous trouvons ca en rentrant dans le container avec ```docker exec``` et en tapant la commande ```grep mail_location /etc/dovecot/conf.d/10-mail.conf```



# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail

Lors de la vérification avec la commande ```docker ps``` et ```netstat -tulpn```, nous constatons que notre serveur mail écoute sur les ports suivants:
* 25 - SMTP, communication entre serveurs mail
* 456 - SMTPS, chiffrement implicite TLS
* 587 - SUBMISSION, envoi des mails
* 143 - IMAP, réception des mails
* 993 - IMAPS, réception des mails implicite en TLS
* 110 & 995 - POP3 & POP3S
* 4190 - SIEVE, utilisé pour le filtrage des mails

- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

L'enregistrement MX du domaine l1-3.ephec-ti.be pointe vers mail.l1-3.ephec-ti.be. Ce dernier possède un enregistrement A pointant vers l’IP publique 54.36.183.216.
Le record PTR est également correctement configuré, ce qui signifie qu’une requête inverse sur l’adresse IP retourne bien le nom du serveur.

Documentez et commentez le résultat MXToolbox de cette étape.  

Nous n'avons pas le résultat car nous faisont le rapport après avoir fini entièrement le tp 

### 2.2.2. SPF
Nous avons ajouté le record suivant dans la zone DNS :
```bash
l1-3.ephec-ti.be. IN TXT "v=spf1 mx -all"
```

Ce record indique que seuls les serveurs listés dans le record MX sont autorisés à envoyer des mails pour notre domaine.


- Documentez et commentez le résultat MXToolbox de cette étape.  
Nous n'avons pas le résultat car nous faisont le rapport après avoir fini entièrement le tp 

- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure. 

Le mail arrive bien vers les adresses extérieures mais atterit dans les spams .

![image](https://github.com/user-attachments/assets/72d34fa3-98f4-40ed-aa48-0dd125d9d551)


### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
D'abord nous générons les clefs DKIM avec la commande 
```bash
docker exec -it mailserver setup config dkim
```

Ensuite nous ajoutons le record DNS TXTavec la clef publique qui se trouve dans ```config/dkim/mail.txt```. Pour finir cette étape il est important de redémarrer le serveur avec ```docker compose down && docker  compose up -d```

- Validez cette configuration en montrant un en-tête de mail
![image](https://github.com/user-attachments/assets/403c9f74-97ac-4804-a626-c3ed24f2652e)

- Montrez et commentez le résultat de l'analyse DKIM Validator. 

![image](https://github.com/user-attachments/assets/d5aa2967-562c-4853-ba34-36a363a16ba8)

Le test DKIM a été effectué avec succès. L'en-tête du mail contient bien une signature DKIM valide. L'analyse effectuéé montre que la clef publique est correctement retrouvée dans le DNS et que les en-têtes ```to```, ```from``` et ```subject``` on été signées, cela assure l'intégrité des champs. Aucun avertissement n'est signalé.

### 2.2.4. DMARC

- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
Le record DMARC est généré par un outil en ligne. Une fois généré, il suffit de l'ajouter dans la zone DNS
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  
Nous n'avons pas le résultat intermédiaire du spamAssassin car nous faisont le rapport avprès avoir complété le tp, voici le score final:

![image](https://github.com/user-attachments/assets/a6bad039-e09f-4456-a359-90329dab1dc5)
Le test effectué via le site DKIM Validator nous a permis d'obtenir un score SpamAssassin de 0.208, ce qui signifie que le mail n'est pas considéré comme du spam. Cependant, une analyse détaillée des résultats révèle plusieurs points d'amélioration pour renforcer la fiabilité de notre service de messagerie.

Pour améliorer ce score nous pourrions optimiser la politique DMARC en passant le p=none à la valeur quarantine ou même reject

Voici la version finale de notre fichier zone 
```bash
$ORIGIN l1-3.ephec-ti.be.
$TTL 3600
@       IN SOA  ns.l1-3.ephec-ti.be. hostmaster.l1-3.ephec-ti.be. (
        2025041402 ; Serial
        3600       ; Refresh
        1800       ; Retry
        604800     ; Expire
        86400      ; Minimum TTL
)
@       IN A    54.36.183.216
@       IN MX 10 mail.l1-3.ephec-ti.be.
@       IN NS   ns.l1-3.ephec-ti.be.
@       IN TXT "v=spf1 mx -all"

ns      IN A    54.36.183.216
www     IN A    54.36.183.216
blog    IN CNAME www
mail    IN A    54.36.183.216
mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzJewOwseaYnPALjE8hI2nZmlswfwCmIC5W+iCPWGHQlkd/yDPeQXpRRAMAiYJwf4PliXBQIcHfEErH8Tf9Cm19ptmyjghR/q2p5qou7P/4HWbkPILNTLGohdKGPGWphbsgGjKTJLS+ReV27E6DQRDHrxAIDegebW/VA+BtROd+ZRWxCkLJ1aNg7v8rCCSb9hnBrzHWG1IJZ+gb"
          "1wpXcZV+mOGrEzBpgTsqkcyXEuTYJwFsAZANHJ9IZHCeqrqtHbtijztg9mdZTdPtyHT2NH0hK59eft43Bf5NQpUnz8mNOY+NyScTVzaLJbLgWYKZnxLq1eMcqxB+xX3X2tP3OAxwIDAQAB" )

_dmarc.l1-3.ephec-ti.be. IN TXT "v=DMARC1; p=none; rua=mailto:trdeth@l1-3.ephec-ti.be; ruf=mailto:trdeth@l1-3.ephec-ti.be; sp=none; ri=86400"
```

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
Dans notre fichier mail.env nous passons la variable ENABLE_SPAMASSASSIN à 1. En envoyant un mail de test gr^ce à l'outil SpamAssassin , nous constatons que le mail est bien rejeté

![image](https://github.com/user-attachments/assets/c9a1380e-00c6-40d9-87f4-9fc8240d33f9)


- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.

# Les résultats MXtoolBox
![image](https://github.com/user-attachments/assets/6fb0e0a9-204b-49f7-b8f6-e11e3d00f517)
![image](https://github.com/user-attachments/assets/5e2dd752-73a6-4646-910b-4becd635b1b9)
![image](https://github.com/user-attachments/assets/17de6670-04bb-46e1-93f8-bc830cdf7ff8)
![image](https://github.com/user-attachments/assets/d9558733-3215-4e22-95f6-315f5392993a)


> certaines parties ont été réécrites avec chatGPT