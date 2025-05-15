# Contexte 

Dans le cadre de la configuration d’un serveur DNS (Bind9 sur Debian), un fichier de zone a été modifié. Dans cette modification, les enregistrements de type NS (nameservers) ont été supprimés de la zone par erreur.

# Conséquences

* Impossible de résoudre les noms de domaine de la zone en question depuis un client distant.

* Les requêtes DNS semblent ne pas recevoir de réponse correcte.

![Capture d'écran 2025-04-25 130635](https://github.com/user-attachments/assets/fad23610-32d8-432f-8ffe-d0aa5a10d85c)

![image](https://github.com/user-attachments/assets/54abbcdc-e431-434b-94b8-5688c32d99fa)

# Reproduire le problème

Les fichiers de configuration nécessaires à la reproduction du problème sont disponibles dans la branche troubleshooting_issue. L’infrastructure mise en place est volontairement simplifiée et comprend uniquement les services DNS et Web.

Une fois ces fichiers transférés sur le VPS et les services correctement démarrés, une tentative de résolution du nom de domaine depuis une machine cliente distante échoue systématiquement. Cela permet de constater le dysfonctionnement lié à la configuration DNS.

# Analyse du problème

Pour analyser le problème nous avons utilisé les outils ```dig``` et ```nslookup```. Nous avons également vérifié les logs du dns ( ceux-ci ne se mettent simplement plus à jour ) et fait un ```checkzone```

* DIG

![image](https://github.com/user-attachments/assets/54abbcdc-e431-434b-94b8-5688c32d99fa)

La commande ```dig``` montre une erreur DNS de type **SERVFAIL**, indiquant que le domaine ```l1-3.ephec-ti.be``` n’a pas pu être résolu car aucune autorité DNS n’est joignable ou valide pour ce sous-domaine.

* NSLOOKUP

```bash
tris@TrisPad:~$ nslookup l1-3.ephec-ti.be
;; connection timed out; no servers could be reached
```
La commande nslookup nous renvoie également un erreur, il ne trouve pas le serveur

* CHECKZONE
```bash
shared# named-checkzone l1-3.ephec-ti.be dns/configFile/l1-3.zone
zone l1-3.ephec-ti.be/IN: has no NS records
zone l1-3.ephec-ti.be/IN: not loaded due to errors.
```

Le checkzone nous permet de mettre le doigt sur le problème, il indique qu'il n'y a pas d'enregistrement ns dans notre fichier de zone

> malheureusement avec l'avancée des tp, nous ne sommes pas en mesure de capturer la trace wireshark correspondante à ce bug. Une trace montrant que le bug est résolu se trouve en toute fin de rapport

# Explication du problème

Les enregistrements NS sont essentiels dans un fichier de zone DNS. Ils indiquent quels serveurs sont autoritaires pour cette zone. Sans ces entrées, la zone n’est pas valide selon la RFC 1035, même si le service Bind9 peut démarrer. Cela entraîne :
* Une résolution DNS qui échoue car le serveur ne peut pas signaler qu’il est autoritaire
* Des erreurs dans les outils comme ```dig``` ou ```nslookup```.

# Description de la solution

Il faut modifier le fichier de zone dans ```dns/configFile/l1-3.zone``` et y ajouter un enregistrement ns

```bash
$ORIGIN l1-3.ephec-ti.be. 
$TTL 3600
@	IN SOA	ns.l1-3.ephec-ti.be. hostmaster.l1-3.ephec-ti.be. (
	2025032302 ; Serial
	3600	   ; Refresh
	1800       ; Retry
	604800     ; Expire
	86400      ; Minimum TTL
)
@	IN A	54.36.183.216
@	IN NS	ns.l1-3.ephec-ti.be.

ns	IN A	54.36.183.216
www	IN A    54.36.183.216
blog    IN CNAME www

# _acme-challenge	IN	TXT	"e2jEvhGLxuEDzVj5pNrjWHRdsxTZ8icKL9uzELv7I2k"
```

Attention à ne pas oublier d'incrémenter le sérial

Pour vérifier la syntaxe du fichier on peut utiliser la commande ```named-checkzone l1-3.ephec-ti.be /etc/bind/db.l1-3.ephec-ti.be ```

Ensuite on fait ```docker compose down```, ```docker compose build``` et ```docker compose up -d```

# Procédure de validation

Pour valider le bon fonctionnement du DNS, nous utiliserons l'outil ```dig``` pour vérifier la présence du NS ( en localhost ), pour vérifier la résolution du blog et du www.

![image](https://github.com/user-attachments/assets/5baf37be-10d8-40bc-ae73-827a68b019bc)
![image](https://github.com/user-attachments/assets/da34b68c-b8c9-44a8-88f3-19a6275a4f80)
![image](https://github.com/user-attachments/assets/51414d7e-414d-49b4-98f4-786b3376b150)

Ensuite, nous vérifions les logs dns avec ```docker logs dns``` 
![image](https://github.com/user-attachments/assets/ac6df0c5-254e-45bb-8e58-4b88213bf9bb)

La capture wireshark montre que tout fonctionne
![image](https://github.com/user-attachments/assets/e09e7ea7-c935-4042-aff3-567959bfdfd7)

Cette trace Wireshark montre une conversation entre 54.36.183.216 et 193.190.65.64. Le premier envoie des données par morceaux, et le second répond "OK, reçu !". Puis, à son tour, le deuxième ordinateur envoie des données, et le premier confirme la réception. Tout se déroule sans erreur, c’est la preuve que la connexion fonctionne bien !








