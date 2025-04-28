# Identifications des biens
## Biens Physiques
* hôte Docker : VPS OVH cloud de Tristan qu’on utilise principalement et deux autres VPS en cas de back-up .
* Ordinateurs et laptops
* Accès SSH (clés privées)

## Biens Logiques
* Certificats TLS/SSL : Let's Encrypt couvrant *.l1-3.ephec-ti.be
* Base de donné MariaDb
* Dossier et fichiers :
     * Configuration DNS (fichier zone, config bind9,..)
     * Configuration WEB(certificat TLS,base de données,..)
     * Configuration mail(Postfix,liste de spam,SpamAssasin, ..)

## Biens immatériels
* Accès au VPS par donnés confidentielles
* Disponibilité des services (comme DNS ,Mail , ..)
* Réputation de l’organisation (domaine ephec)

# Schéma réseau

![Screenshot_20250428_124249_touchnotes](https://github.com/user-attachments/assets/b0b7e90c-251b-49e4-bb05-283cc2ef1734)

# Vulnérabilités et menaces
