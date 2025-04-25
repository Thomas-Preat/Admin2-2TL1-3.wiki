-- Ceci n'est pas le définitif ( voir wiki troubleshooting_final )
-- Les fichiers utilisés sont ceux sur le main
# 1 Le problème

## Description du bug
Après avoir rencontré un problème lors de la mise en place du service mail sur le VPS, nous avons restauré un backup pour remettre en place la configuration DNS. Cependant, après la restauration, le serveur DNS ne répond toujours pas aux requêtes, le site n'est plus accessible, et les logs ne se mettent plus à jour. Malgré le container qui semble tournernormalement, il est impossible d'obtenir des informations sur l'état du serveur, car les logs sont figés. Les tentatives de résoudre ce problème en redémarrant le service DNS et en vérifiant la configuration n'ont donné aucun résultat positif.

- Résultat attendu : Le site devrait être accessible via le DNS et les logs devraient se mettre à jour correctement. Un dig devrait renvoyer un status ```NOERROR```

- Résultat obtenu : Le site est inaccessible et les logs ne se mettent plus à jour, rendant le diagnostic difficile. Un dig, aussi bien que sur le www, le blog ou juste l1-3.ephec-ti.be renvoie un ```SERVFAIL```


![Image](https://github.com/user-attachments/assets/98008556-ef8f-4451-8bc2-84255d372ae3)

![Image](https://github.com/user-attachments/assets/8483a21d-a6e7-4569-9d1e-32528a1a99be)

## Descriptif du système

### Infrastructure : VPS OVH sur Debian 12 (bookworm) avec Bind9 et un service mail (Postfix)

###  Logiciels utilisés

- **Debian GNU/Linux 12 (bookworm), Kernel Linux 6.1.0-31-cloud-amd64**
- **Docker v20.10.24+dfsg1, build 297e128**
- **Nginx** (version stable)
- **Bind9 v9.18**
- **Postfix 3.7.0**
- **Docker**
- **dig / nslookup** pour les tests DNS
- 
# 2. Analyse du problème

## Symptôme 1 : Problème de résolution DNS pour le domaine `l1-3.ephec-ti.be`
- **Commande utilisée :** `dig l1-3.ephec-ti.be`
- **Résultat obtenu :**  
```bash
; <<>> DiG 9.18.30-0ubuntu0.24.04.2-Ubuntu <<>> l1-3.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 63143
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;l1-3.ephec-ti.be.              IN      A

;; Query time: 254 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Apr 13 16:27:42 CEST 2025
;; MSG SIZE  rcvd: 45
```

- **Conclusions :**  
- La réponse du serveur DNS montre un **status SERVFAIL**, ce qui indique une défaillance dans la résolution DNS pour le domaine `l1-3.ephec-ti.be`.
- La commande `dig` n'a pas renvoyé d'adresse IP, ce qui montre que la résolution DNS échoue.
- Le serveur DNS qui a répondu est `10.255.255.254`, suggérant qu'il s'agit d'un serveur local (probablement le serveur Bind9 sur le VPS).
- Le problème pourrait être lié à une mauvaise configuration du serveur DNS, une erreur dans les fichiers de zone ou un problème avec les enregistrements NS.

## Symptôme 2 : Les logs DNS ne se mettent plus à jour
- **Commande utilisée :** Vérification des logs DNS via `journalctl -u bind9` ou `/var/log/syslog`
- **Résultat obtenu :** Les logs DNS ne montrent aucune nouvelle entrée ou erreur depuis un certain moment.
- **Conclusions :**  
- L'absence de mise à jour dans les logs pourrait indiquer un blocage du service Bind9 ou une configuration erronée qui empêche l'écriture des nouveaux événements dans les logs.
- Cela peut aussi signifier que le service DNS ne fonctionne pas correctement ou que le serveur ne reçoit plus de requêtes DNS.



# 3 Explication du problème

Le problème était simplement qu'après une modification du fichier zone dans dns/configFile/l1-3.zone et de la restauration du backup Nous n'avons pas exécité la commande docker compose --build

> texte réécris avec chat gpt pour la mise en forme

