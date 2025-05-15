# Identifications des biens
## Biens Physiques
* Serveurs VPS : principal hébergé chez OVH Cloud (Tristan), utilisé pour la production ; deux VPS supplémentaires disponibles pour la mise en place de solutions de secours (back-up)( Denis & Thomas )
* Postes de travail : ordinateurs fixes et ordinateurs portables utilisés pour l'administration et la supervision du système.
* Accès SSH : clés privées stockées sur les machines autorisées pour l'accès sécurisé aux serveurs.

## Biens Logiques
* Certificats TLS/SSL : Let's Encrypt couvrant ```*.l1-3.ephec-ti.be```
* Base de donné MariaDb
* Configurations et fichiers de service :
     * Configuration DNS : fichiers de zones et configurations du service BIND9.
     * Configuration Web : gestion des certificats TLS/SSL, configurations applicatives, accès à la base de données.
     * Configuration Mail : paramétrages du service de messagerie (Postfix, filtres anti-spam, SpamAssassin, listes noires/blanches, etc.).

## Biens immatériels
* Accès sécurisé au VPS : gestion des données confidentielles nécessaires à l'administration (mots de passe, clés SSH, secrets applicatifs).
* Disponibilité des services : maintien en conditions opérationnelles des services critiques tels que DNS, mail et hébergement web.


* Réputation de l’organisation (domaine ephec)

# Schéma réseau

![Screenshot_20250428_140024_touchnotes](https://github.com/user-attachments/assets/1555df42-8ab2-40f7-aac1-773f3ec7a226)

Le VPS héberge plusieurs services grâce à Docker. Tous les services tournent sur dans des containers ce qui nous permet d'isoler les différentes parties de l'infrastucture. 

Un pare-feu filtre les connexions entrantes.

NGINX est le point d'entrée principal, il reçoit les requêtes HTTP et HTTPS qui viennent d'internet et les redirigent vers le bon service.

PHP est placé en dmz, il gère tout ce qui est logique du site, ce service communique avec la DB qui ,elle, est volontairement isolée et accessible uniquement par le conrainer PHP pour éviter tout contact avec l'extérieur - piratage ou fuite de données.

Le serveur DNS s'occupe quand à lui de traduire les noms de domaine en adresses IP. Le container mail permet d'envoyer et de recevoir des mails.

Le fait que chaque service soit dans son propre réseau Docker nous permet d'avoir une bonne isloation donc plus de sécurité et une organisation propre et structurée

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
     * Stockage sécurisé des mots de passe et des clés SSH dans un endroit physique protégé, inaccessible au public et réservé aux personnes autorisées.

* Contre-mesures techniques :
     * Mise en place des protocoles SPF, DKIM et DMARC pour sécuriser l'envoi des e-mails et protéger contre l'usurpation d'identité.
     * Activation du filtre anti-spam SpamAssassin pour réduire le risque de spam et d'attaques par messagerie.
     * Déploiement du DNSSEC pour sécuriser les réponses DNS et prévenir les attaques d'empoisonnement de cache.
     * Sécurisation des accès HTTP en forçant le HTTPS et en obtenant un certificat TLS/SSL valide (Let's Encrypt).
     * Configurer des limites (comme ```rate-limit```, ```max_requests ```, etc.)
     * Utilisation du paramètre ```restart: always``` dans Docker Compose pour garantir la relance automatique des conteneurs en cas de panne.
     * Chiffrement des communications via TLS pour protéger la confidentialité et l'intégrité des échanges
     * Mise en place de procédures de sauvegarde régulières pour les fichiers de configuration et la base de données MariaDB, afin de garantir la disponibilité et la reprise rapide en cas d'incident.

# Gestion des risques résiduels et procédures de détection / réaction / récupération
## Risques Résiduels
Malgré la mise en œuvre des contre-mesures identifiées, certains risques persistent, notamment face à des attaques sophistiquées, des erreurs humaines ou des vulnérabilités inconnues.

## Procédures de détection :
* Mise en place d'outils d'analyse pour détecter les spams et les activités anormales sur le service de messagerie.
* Utilisation de Fail2Ban pour détecter et bloquer les tentatives d'intrusion par force brute sur SSH, SMTP, et autres services critiques.
* Analyse régulière des logs des services (web, mail, DNS, base de données, système) afin d'identifier rapidement des comportements suspects ou des anomalies.

## Réaction et Récupération
* Identification rapide des ressources compromises à l'aide des journaux système et des outils de surveillance.
* Isolement des services ou des conteneurs affectés pour limiter la propagation.
* Restauration des services critiques en utilisant les sauvegardes (back-ups) disponibles, en suivant les procédures de reprise d'activité documentées.

## Amélioration continue

* Vérification quotidienne de l'état de fonctionnement des services critiques.
* Application régulière des mises à jour de sécurité (système d'exploitation, logiciels, services).
* Analyse périodique des journaux (logs) pour anticiper d'éventuelles défaillances ou intrusions.
* Adaptation régulière des procédures de sécurité en fonction des nouvelles menaces et des retours d'expérience.











> Rapport partiellement reformulé à l'aide de chatGPT





