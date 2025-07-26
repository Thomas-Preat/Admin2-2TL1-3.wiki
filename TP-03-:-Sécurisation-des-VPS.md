Noms des auteurs :  PREAT Thomas, Valcke Tristan, SABACEAG Denis
Date de réalisation : 04/03/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation

La mise à jour du système est faite avec la commande suivante : ```sudo apt update```

- [ ] Modifier le port d'écoute SSH par défaut.  

Pour modifier le port d'écoute par défault, il faut modifier le fichier de configuration ```/etc/ssh/sshd_config``` en y accédant avec ```sudo``` pour avoir les privilèges administrateurs.
Dans ce fichier, nous avons localisé la ligne contennat le port par défault (22). Il est recommandé par OVH de changer cette valeur par nombre compris entre 46152 et 65535. Si la ligne est commentée, il faut la décommenter.
Une fois la modification effectuée, il faut enregistrer le fichier et appliquer les changements en redémarrant le service ssh avec la commande ```sudo systemctl restart sshd```

- [ ] Créer un utilisateur avec des droits restreints

pour créer un utilisateur avec des droits restreints, on utilise la commande ```sudo adduser <username>```, on remplace le <username> par le nom choisit pour l'utilisateur. Le système demandera ensuite de définir un mot de passe pour ce compte. Il sera aussi possible de renseigner des informations sur l'utilisateur comme son nom complet et d'autres détails mais cette étape n'est pas impérieuse.

- [ ] Désactiver l'accès SSH de l'utilisateur ```root```

Pour renforcer la sécurité du serveur, il est recommandé de désactiver l'accès ssh pour l'utilisateur ```root```. Pour ça, il faut se rendre dans le fichier```/etc/ssh/sshd_config``` avec ```sudo```. Dans le fichier, il faut localiser la ligne ```PermitRootLogin yes``` qu'il faut changer par ```PermitRootLogin no```. Si la ligne est commentée, il faut la décommenter. 
Pour finir, il faut redémarrer le service ssh grâce à la commande ```sudo systemctl restart sshd```

- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```Pas encore réalisé```
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

Linstallation de fail2ban se fait avec la commande ```sudo apt install fail2ban```. Un fois installé, il est recommander de copier le fichier de configuration par défault et de le personnaliser. La copie se fait avec la commande ```sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local```
Pour modifier le nouveau fichier de configuration, il faut l'ouvrir avec ```sudo``` pour disposer des droits d'administrateur. Une fois dans le fichiern, il faut localiser la partie ssh et remplacer le port par défault.
![image](https://github.com/user-attachments/assets/c92e0c82-afda-4637-a74b-9b9fd156d0ef)
Enfin, il faut enregistrer le fichier puis redémarrer le service fail2ban avec la commande ```sudo systemctl restart fail2ban```

## 2. Mise en place de l'authentification SSH par clé

La première étape est de générer une paire de clefs ssh ( publique et privée ) sur la machine locale avec cette commande : ```ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa```. Cela va créer deux clefs (id_rsa et id_rsa.pub) qui seront stockées dans le répertoire ```~/.ssh/```. Lors de la création des clefs, la machine demande si l'on veut créer une passphrase mais nous avons sauté cette étape.
Une fois les clefs générées, nous les copions sur le VPS avec la commande ```ssh-copy-id -p <port> debian@<ipv4>``` qui va copier le contenu de la clef publique dans le fichier ```~/.ssh/authorized_keys``` dans le répertoire debian du vps, ce qui va authoriser la connexion sans mot de passe.
Pour tester le bon fonctionnement, on se déconnecte du vps et on essaye de se reconnecter avec la commande ```ssh -p <port> debian@<ipv4>```. Si tout est bien configuré, la connexion devrait s’établir automatiquement sans demande de mot de passe.
Une fois que la connexion par clef est effective, nous désactivons l'authentification par mot de passe Pour cela, nous nous rendons dans le fichier de configuration ssh en mode superviseur avec cetet commande : ```sudo nano /etc/ssh/sshd_config```. Nous recherchons la ligne ```PasswordAuthentication yes``` pour la remplacer par ```PasswordAuthentication no```

## 3.  Prise en main du VPS

Site déployé sur le VPS de Tristan

![image](https://github.com/user-attachments/assets/d20862fa-ada0-41b8-bec7-4e0c98001e54)

![image](https://github.com/user-attachments/assets/ae55a0ee-5f00-424c-8aff-a2567304c8ff)

