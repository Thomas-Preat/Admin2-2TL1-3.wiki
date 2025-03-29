Noms des auteurs :  PREAT Thomas, Valcke Tristan, SABACEAG Denis
Date de réalisation : 22-03-2025

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

Dans le user que nous utilisons, le user 'shared', nous avons un dossier ```dns```. Le dossier contient le ```Dockerfile```, le ```compose.yml``` et un dossier ```configFile``` qui sera lui-même composé des fichiers ```l1-3.zone``` et de ```named.conf```
**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

Le repo sera composé du dossier ```dns```, qui aura la même structure que dans le vps

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 

Le déploiement est effectué avec Docker et ```compose.yml```, tandis que la configuration du service DNS est gérée via ```named.conf``` et les fichiers de zone

### Nom de domaine 
```l1-3.ephec-ti.be```

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

Le serveur Bind répond aux requêtes DNS, mais aucune configuration de zone n'est définie. Il fonctionne de manière basique, sans règles de sécurité ou configurations particulières.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
* Désactivation de la récursion et de la mise en cache
* Autorisation des requêtes DNS depuis n'importe quelle source pour accepter les requêtes provenant de tout internet
* Configuration du serveur en tant que serveur principal de la zone.
* Désactivation du transfert de zone, car il n'y a pas de serveur secondaire.

- Pourquoi interdit-on la récursion ? 
C'est une mesure de sécurité, ça empêche que le serveur soit utilisé comme résolveur public
- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  
Non car OVH s'en occupe déjà


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  
[named.conf](https://github.com/Thomas-Preat/Admin2-2TL1-3/blob/main/dns/configFile/named.conf)
```bash
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-3.ephec-ti.be." {
  type master;
  file "/etc/bind/zone/l1-3.zone";
  allow-transfer {
        none;
        };
  inline-signing yes;
  dnssec-policy default;
};
```

[l1-3.zone](https://github.com/Thomas-Preat/Admin2-2TL1-3/blob/main/dns/configFile/l1-3.zone)
```bash
$ORIGIN l1-3.ephec-ti.be.
$TTL 3600
@       IN SOA  ns.l1-3.ephec-ti.be. hostmaster.l1-3.ephec-ti.be. (
        2025032001 ; Serial
        3600       ; Refresh
        1800       ; Retry
        604800     ; Expire
        86400      ; Minimum TTL
)
@       IN NS   ns.l1-3.ephec-ti.be.
ns      IN A    54.36.183.216
www     IN A    54.36.183.216
blog    IN CNAME www
```

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
Pour valider, nous avons fait un ```dig @54.36.183.216 l1-3.ephec-ti.be NS``` depuis une machine extérieure. ici depuis l'ordinateur de Tristan en installant WSL
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

![delegation2](https://github.com/user-attachments/assets/12c473d4-4fe5-40e1-9d4a-5f8895ace8b4)

* Le serveur répond sans erreur - ```status : NOERROR```
* Le serveur est autoritaire pour ```l1-3.ephec-ti.be```, flag ```aa```
* Un enregistrement NS est trouvé : ```l1-3.ephec-ti.be. IN NS ns.l1-3.ephec-ti.be.```
* L'enregistrement A pour ```ns.l1-3.ephec-ti.be``` pointe vers ```54.36.183.216```
* La récursion est désactivée (avertissement : ```recursion requested but not available```)


Le serveur DNS fonctionne bien et est bien configuré

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

Les logs sont accessibles via ```docker logs dns```, ils sont redirigés vers le stdout

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

```bash
FROM ubuntu/bind9          #Image de base utilisée

COPY configFile/named.conf /etc/bind/named.conf      # copie named.conf
COPY configFile/l1-3.zone /etc/bind/zone/l1-3.zone          # on copie le fichier de zone

RUN apt-get update && apt-get -y install nano          #maj des paquets dsipo
RUN chown -R bind:bind /etc/bind/zone && chmod -R 770 /etc/bind/zone          # donner droits d'écriture

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]          # commande par défault quand le conteneur est démarré
```
- Comment avez-vous validé votre image ? 
Nous l'avons validé avec Zonemaster
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
```bash
l1-3  IN NS ns.l1-3.ephec-ti.be.
ns.l1-3 IN A 54.36.183.216
```
- Montrez via des screenshots que la délégation fonctionne.  
![image](https://github.com/user-attachments/assets/f4d11470-57ea-48b8-8cae-fb46af094dc6)
## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
 
![image](https://github.com/user-attachments/assets/d606afe0-d341-45ed-b7f4-0e2fdfaff5ea)

- Expliquez avec vos mots ce que signifie chaque test

* **Cohérence** : vérifie si les infos DNSsont synchronisées
* **Système** : vérifie que leserveur DNS fonctionne correctement et qu’il est bien configuré
* **Basique** : teste les réponses de base du DNS - ex: véridier que le nom de domaine répond
* **Adresse** : regarde si votre domaine pointe bien vers une adresse IP correcte

![image](https://github.com/user-attachments/assets/b33430ba-20f2-4eb1-b5dc-9fc625d4d3eb)

Ici, l'avertissement signifie que nous n'avons pas d'enregistrement inverse dns (PTR). Pour régler le problème, il faudrait demander à OVH d'ajouter un PTR pour l'ip de notre serveur de noms
* **Connectivité** : vérifie si les serveurs DNS sont joignables depuis l’extérieur

![image](https://github.com/user-attachments/assets/ff5ea856-7c8a-409d-ad7d-234601661a04)

le problème est que toutes les adresses IPv4 des serveurs faisant autorité se trouvent dans le même AS (16276) et toutes les adresses IPv4 des serveurs de noms sont annoncées dans le même préfixe IPv4. La solution serait de répartir les serveurs de noms sur différents préfixes IPv4

* **DNSSEC** : teste la sécurité DNS (DNSSEC)

![image](https://github.com/user-attachments/assets/634c7368-821b-42ef-84f8-34f164ba7a7d)

La solution serait d'ajouter un enregistrement DS dans la zone parente qui correspond à la clé publique DNSKEY de la zone enfant

* **Délégation** : vérifie si la délégation du domaine aux serveurs DNS est correcte

![image](https://github.com/user-attachments/assets/2b009b42-e404-488f-bb29-deb057b65fba)

Le problème est que le nombre de serveurs de noms dans la config de zone ne respecte pas le minimum requis, il faudrait au moins deux serveurs de noms mais ici pour les tp nous n'en avons qu'un

* **Serveur de nom** : Analyse si le serveur dns répond bien

Le serveur DNS révèle la version de son logiciel dans ses réponses DNS, il faut modifier le configuration dans le serveur dns pour y ajouter ```version "not currently available";``` . Une fois la commande effectuée, l'avertissement persiste. Il faudra donc regarder plus longuement à ce problème

* **Syntaxe** : Vérifie les enregistrements DNS
* **Zone** : vérifie la configuration générale du fichier zone 

![image](https://github.com/user-attachments/assets/aa8ee7a7-e8d5-45e2-8028-336579492116)

Il n'a pas encore d'enregistrement MX, ce point sera réglé après le tp sur la mise en place du mail. Il n'y a aucune politique SPF, ce qui peut causer des problèmes pour les envois de mails. Cette partiue sera également à configurer pendant le tp mail


- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

La configuration globale semble assez correctemais il reste des points à améliorer. Les noms de serveurs répondent bien et la cohérence de la zone est bonne. 
Des avertissementys apparaissent sur la connectivité et la délégation DNSSEC, ce qui peut potentiellement impacter la sécurité et la fiabilité.

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées

Pour configurer DNSSEC sur bind9, il faut ajouter deux ligne dans notre fichier de configuration ```named.conf``` : 
```inline-signing yes;```, qui indique que les signatures seront stockées dans un fichier séparé de la zone; cela permet d'éviter que la signature soit directement insérée dans le fichier de zone.
```dnssec-policy default;``` spécifie qu'on utilise la politique par défault de dnssec qui, entre autres, configure automatiquement la génération des clés et la signature des enregistrements de la zone

Une fois ces deux lignes ajoutées, il faut redémarer le service dns pour prendre en compte les mises à jour.

- Après redémarrage de votre serveur, quels changements observez-vous? 

DNSSEC protège la zone DNS, des nouveaux enregistrements de signatures sont dans la zone

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
Il faut se rendre dans le container dns avec la commande ```docker exec -it dns bash```, ensuite se rendre dans le dossier ```/var/cache/bind``` et taper la commande ```dnssec-dsfromkey -2 <clef.key>```. La commande retourne le record DS

- Reproduisez ici votre record DS. 

```CC5BC9576BECB20EF00804A6FB423B0D6A09D8680CF145C94D5A948AD6A741CE```


## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

* Avec l'outil en ligne dnssec-analyser, nous observons que tous les champs dnssec sont ok, à l'exeption du RR DS de la zone parente, ce qui est normal comme expliqué dans la partie zonemaster du rapport

![image](https://github.com/user-attachments/assets/c0c716ae-4d64-400e-9561-d7db10b1e85b)

* On vérifie si le RR est signé pour www avec un ```dig```

![image](https://github.com/user-attachments/assets/d022d4a9-e27c-4ba8-ae34-a774034c5b1b)

* Le 3eme outil est delv 

Delv nous renvoie pour l'instant un problème de chaine de confiance mais il y a la même erreur avec google.com. Nous cherchons actuellement une solution

![image](https://github.com/user-attachments/assets/ee0b385e-ad8c-41fa-9bec-f33d42778e30)


## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

Pour contrôler si un résolveur BIND effectue une validation DNSSEC, l'instruction principale à utiliser est **`dnssec-validation`**. Cette instruction permet de définir si le résolveur doit activer ou non la validation DNSSEC. Les options disponibles sont :

- **`dnssec-validation auto`** : Activation automatique de la validation DNSSEC avec une liste de clés racine préconfigurées.
- **`dnssec-validation yes`** : Validation DNSSEC forcée pour toutes les réponses.
- **`dnssec-validation no`** : Désactivation de la validation DNSSEC.

En complément, l'instruction **`trust-anchor`** permet de spécifier des ancres de confiance pour la validation DNSSEC.

> Cette dernière partie a été rédigée par ChatGPT.

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  