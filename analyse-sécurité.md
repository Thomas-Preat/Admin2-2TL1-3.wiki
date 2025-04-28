# Identifications des biens
## Biens Physiques
* hôte Docker : VPS OVH cloud de Tristan qu’on utilise principalement et deux autres VPS en cas de back-up .
* Ordinateurs et laptops
* Accès SSH (clés privées)

## Biens Logiques
* Certificats TLS/SSL : Let's Encrypt couvrant ```*.l1-3.ephec-ti.be```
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

Tableau basé sur la CIA (Confidentiality, Integrity, Availability)

| Service \ Container | CONFIDENTIALITY | INTEGRITY | AVAILABILITY |
|----------------------|-----------------|-----------|--------------|
| **DNS (BIND9)** | - Allow-transfer peut résulter en vol des fichiers | - Empoisonnement du cache<br>- Attaque sur les RR de la zone | - DoS<br>- Saturation CPU => crash de `named` |
| **NGINX** | - HTTP non sécurisé => interception des cookies | - Si TLS mal configuré => injection de contenu | - Pas de rate-limit => flood HTTP, crash du container web |
| **PHP-FPM** | - Lecture des fichiers sensibles, variables d’environnement | - Inclusion de backdoors ou injection de code | - Saturation CPU/mémoire, indisponibilité du pool |
| **MariaDB** | - Vol d’accès complet<br> | - Vol des informations dans la base de données  | - Pas de max_connections => DoS par saturation des connexions |
| **Docker Compose** | - Fuite de mots de passe si fichiers `.env` visibles (`docker inspect`) | - Image non vérifiée (tag `latest`) → insertion de code malveillant | - Pas de `restart: always` => containers tombés non relancés |
| **VPS** | - Exposition de mots de passe ou clés SSH => accès complet | - Accès non-autorisé à la configuration Docker et modifications | - Rater des mises à jour |
| **MAIL** | - Certificat TLS non protégé => vol d’identifiants et de contenu | - Absence de SPF/DMARC/DKIM => falsification du contenu | - Counter-Spam mal configuré => flood SMTP, bounce-loops => file d’attente saturée |

## Évaluation des risques

| # | Menace                         | Probabilité | Impact | Risque | Contre-Mesure |
|---|---------------------------------|-------------|--------|--------|---------------|
| 1 | Cache poisoning DNS             | Moyen       | Fort   | Élevé  | Activer DNSSEC et publier les clés DS dans la zone parente |
| 2 | Accès Docker fichiers et configs | Moyen       | Fort   | Élevé  | Confidentialité et gestion vigilante des mots de passe et clés SSH |
| 3 | HTTP flood                      | Élevé       | Élevé  | Élevé  | Configurer `limit_req` |
| 4 | Traffic HTTP non sécurisé       | Élevé       | Fort   | Élevé  | Rediriger tout HTTP vers HTTPS, obtenir certificat Let’s Encrypt |
| 5 | Absence de SPF / DKIM / DMARC    | Élevé       | Fort   | Moyen  | Mettre en œuvre SPF / DMARC / DKIM |
| 6 | Spam, flood SMTP                | Moyen       | Moyen  | Moyen  | `ENABLE_SPAMASSASSIN=1` |
| 7 | Open relay SMTP mal configuré   | Moyen       | Fort   | Élevé  | Interdire le relais pour les IP externes |

## Mise en oeuvre de contre-mesures
* Contre-mesures organisationnelles (personnes) :
     * Formation & sensibilisation; S’informer sur l’accès aux mots de passe et les potentilles erreurs et les risques si les mots de passe sont partagés
* Contre-mesures physiques:
     * Mots de passes et clés SSH déposés dans un endroit physique bien sécurisé sans accès public
* Contre-mesures techniques :
     * Set up des SPF /DKIM/DMARC
     * Activer le SpamAssassin
     * Set up de DNSSEC
     * Sécurisation d’HTTP et obtention du certificat
     * Configurer des limites (comme « rate-limit », « max_requests », etc.)
     * Dans le docker avoir le « restart :always »
     * Chiffrement TLS
     * Back-up des configurations et de la DB

# Gestion des risques résiduels et procédures de détection / réaction / récupération
## Risques Résiduels
Après avoir pris les contre-mesures citées, nous sommes encore sensibles à des attaques.

## Procédures de détection :
* Utilisation des outils pour reconnaitre les spam
* Utilisation de fail2ban
* Vérifier les logs

## Réaction et Récupération
Trouver les endroits compromis et utilisation des back-ups

## Amélioration continue
* Vérification de fonctionnement chaque jour
* Mise à jour régulière
* Vérification des logs de temps en temps







