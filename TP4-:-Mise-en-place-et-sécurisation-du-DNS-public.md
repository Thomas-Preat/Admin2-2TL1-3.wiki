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
on a fait un ```dig```
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
- Comment avez-vous validé votre image ? 
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  