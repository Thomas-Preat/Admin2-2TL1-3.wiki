# Contexte 

Dans le cadre de la configuration d’un serveur DNS (Bind9 sur Debian), un fichier de zone a été modifié. Dans cette modification, les enregistrements de type NS (nameservers) ont été supprimés de la zone par erreur.

# Conséquences

* Impossible de résoudre les noms de domaine de la zone en question depuis un client distant.

* Les requêtes DNS semblent ne pas recevoir de réponse correcte.

![Capture d'écran 2025-04-25 130635](https://github.com/user-attachments/assets/fad23610-32d8-432f-8ffe-d0aa5a10d85c)

![image](https://github.com/user-attachments/assets/54abbcdc-e431-434b-94b8-5688c32d99fa)

# Étapes pour reproduire le problème

Les fichiers nécéssaires sont dans la branche

