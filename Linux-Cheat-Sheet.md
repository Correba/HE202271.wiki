# Dossiers et fichiers
* **ls :** Affiche les fichiers et dossiers
> * **-l :** Affiche avec des informations détaillés 
> * **-a :** Affiche les fichiers et dossiers caché
> * **-h :** Affiche les informations sous un format lisible

* **cd :** Change de dossier
* **pwd :** Affiche le dossier courant
* **mkdir :** Crée un nouveau dossier
* **rm :** Efface des fichiers ou dossier
> * **-r :** Efface le dossier et son contenu
> * **-f :** Efface sans confirmer
> * **-d :** Efface un dossier vide

* **cp :** Copie les fichiers ou dossiers
> * **-r :** Copie aussi le contenu du dossier

* **mv :** Déplace ou change le nom d’un fichier ou dossier
* **touch :** Crée un fichier vide
* **cat :** Affiche le contenu d’un fichier
* **head :** Affiche les première lignes d’un fichier
> * **-n :** Spécifie la quantité de lignes à afficher

* **tail :** Affiche les dernières lignes d’un fichier
> * **-n :** Spécifie la quantité de lignes à afficher

* **find :** Cherche des fichiers ou dossiers
> * **-name :** Cherche par nom de fichier
> * **-type :** Cherche par type de fichier

* **vi(m) :** Ouvre un fichier sous l’utilitaire d’écriture VIM
> * **I :** Éditer le fichier
> * **ESC :** Revenir au menu
> * **W :** Sauvegarder le fichier
> * **Q :** Quitter le fichier

# Permission
* **chmod :** Change les permissions d’un fichier
> * **u :** Permissions utilisateur
> * **g :** Permissions de groupe
> * **o :** Permissions d’autre
> * **+ :** Ajouté des permissions
> * **- :** Retiré des permissions
> * **= :** Définir exactement les permissions


* **chown :** Change l’utilisateur propriétaire du fichier
* **chgrp :** Change le groupe propriétaire du fichier
* **umask :** Défini les permissions par défaut 
* **adduser :** Ajoute un utilisateur au système
* **addgroup :** Ajoute un groupe au système

# Processus
* **ps :** Affiche les processus actif
> * **aux :** Affiche tous les processus
> * **-e :** Affiche les processus en utilisant la syntaxe standard
> * **-ejH :** Affiche un arbre des processus actifs sur le système

* **kill :** Termine un processus
> * **-9 :** Force la terminaison d’un processus
> * **-s :** Envoie un certain signal (une action) au processus
> * **-l :** Affiche la liste des signaux possibles

* **pkill :** Termine un processus basé sur son nom
* **pgrep :** Affiche les processus selon leur nom
* **grep :** Cherche un pattern ou une expression dans un fichier et affiche la ligne correspondante
> * **-i :** Ignore les majuscules
> * **-v :** Affiche les lignes qui ne corresponde pas
> * **-r ou -R :** Cherche le contenu de dossier
> * **-l :** Affiche seulement le nom des fichiers avec un contenu correspondant
> * **-n :** Affiche le numéro de la ligne à côté de la ligne correspondante
> * **-w :** Cherche une correspondance complète du mot et non seulement une partie
> * **-c :** Conte le nombre de ligne au lieu de les affiché
> * **-e :** Spécifie plusieurs pattern a cherché 
> * **-A :** Affiche des lignes après la ligne correspondante
> * **-B :** Affiche des lignes avant la ligne correspondante
> * **-C :** Affiche des lignes avant et après la ligne correspondante

# Information système
* **uname :** Affiche des informations systèmes
> * **-a :** Affiche toutes les informations

* **whoami :** Affiche l’utilisateur actuelle

# Installation
* **sudo :** Exécute une commande comme administrateur
* **apt :** 
> * **install :** Installe un package
> * **update :** Met à jour un package
> * **list :** Affiche une liste de tous les packages installés sur le système et de leur version

# Réseau
* **ifconfig :** Affiche les informations des interfaces réseau
* **ip addr :** Affiche les adresses ip des interfaces du système
* **ping :** Envoie une requête ICMP a un autre appareil pour vérifier la connexion
> * **-i :** Sépare chaque paquet par un intervalle de temps

* **arp :** Affiche la table ARP du système (ensemble des adresses MAC contenu dans la machine)
* **route :** Affiche la table de routage disponible du système
* **traceroute :** Affiche la liste des réseaux nécessaire au ping entre le système et l’interface ciblé
* **netstat :** Affiche les connexions réseau et leur statistiques 
> * **-lnptu :** Affiche tous les ports actifs et les écoute de connexion TCP et UDP

* **telnet :** Établit une connexion TELNET avec une interface distante
* **ssh :** Se connecté en toute sécurité a un autre appareil
* **scp :** Copie en toute sécurité un fichier vers un autre appareil
* **sftp :** Copie un fichier sur des machines distantes (transfert de fichiers) via un programme interactif

# Redirection I/O
* **cmd < fichier :** L’input d’une commande est reçu  d’un fichier
* **cmd > fichier :** Stdout d’une commande est envoyé dans un fichier
* **cmd 2> fichier :** Stderr d’un commande est envoyé dans un fichier
* **cmd 2>&1 :** Stderr d’une commande est envoyé au même endroit que stdout
* **cmd1 <(cmd2) :** Output de la commande 2 est utilisé comme input pour la commande 1
* **cmd > /dev/null :** Élimine l’output en l’envoyant au null device
* **cmd &> fichier :** Envoie tous les output de la commande au fichier
* **cmd 1>&2 :** Stdout d’une commande est envoyé au même endroit que stderr
* **cmd >> fichier :** Ajoute l’output a la fin du fichier (append)
* **cmd1 | cmd2 :** Applique le résultat de cmd1 comme paramètre de cmd2
* **cmd1 && cmd2 :** Exécute cmd2 si cmd1 ne produit pas d’erreurs

# Fichiers de configuration
* **/etc :** Configuration du système (répertoire)
* **/etc/networks :** Réseaux connus
* **/etc/hosts :** Adresses DNS (les noms d’hôtes connus par le système)
* **/etc/host.conf :** Options de configuration de la librairie standard de C sur le système
* **/etc/resolv.conf :** Options de configuration de la gestion DNS du système
* **/etc/services :** Liste des services, de leur port, du protocole utilisé et d’informations supplémentaires
* **/etc/sysconfig :** Scripts et fichiers de configuration du système (répertoire)
* **/etc/default :** Configuration par défaut du système
* **/etc/default/useradd :** Configuration par défaut des utilisateurs à leur création
* **/etc/passwd :** Attributs des utilisateurs                 
* **/etc/shadow :** Attributs confidentiels des utilisateurs (mots de passe)
* **/etc/group :** Attributs des groupes d’utilisateurs  
* **/etc/fstab :** Informations statiques du système (système des fichiers, points de montage, options de montage)
* **/etc/rsyslog.conf :** Règles des journaux de requête et des permissions au sein du système
* **/etc/sudoers :** Permissions accordées à la commande « sudo »

# Fichiers de logs
* **/var/log :** Journaux de requêtes (log) du système
* **/var/log/messages :** Messages globaux du système

# Gestion de service
* **systemctl :** Exécute une commande en contrôlant le système systemd et gère le gestionnaire de services
* **systemctl list-unit-files :** Liste l’ensemble des fichiers du système
> * **--type  :** Liste uniquement les fichiers d’un certain type
* **systemctl start :** Démarre une unité ou un service au sein du système
* **xxx.target :** Fichier qui comprend un groupe de plusieurs unités ou services ; permet de cibler des groupes entier d’unité d’un coup
