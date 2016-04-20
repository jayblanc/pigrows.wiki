### PiGrows Master

**Usage**

Le Maître doit faire plusieurs choses : 
* Se connecter à internet via le modem 3G 
* Récupérer la dernière configuration des caméra depuis le serveur
* Se connecter à l'esclave pour récupérer une prise de vue puis l'éteindre
* Récupérer une prise de vue via sa propre caméra
* Uploader les prises de vue via la connexion 3G
* Eteindre le Pi

* Si le maître n'arrive pas à faire la connexion internet, il effectue une prise de vue avec les valeurs par défaut et fonctionne en mode 'offline' ; c'est à dire sans upload jusqu'à une nouvelle connexion. Dans ce cas, les prises de vues sont conservées sur la carte SD du maître.
* Le fichier de log et les prises de vues du maître sont dans /home/pi/pigrows par defaut

**Configuration**

La configuration peut se faire en accédant à la carte SD depuis un ordinateur linux ou sachant monter les partitions EXT4. 

Plusieurs fichiers de configurations sont utilisés sur le maître : 
* `/etc/wvdial.conf` contient les paramètres de connexion 3G
* `/home/pi/pigrows.sh` contient la routine du cycle de vie du maître, en tête de fichier, les différents paramètres peuvent être modifiés (adresse du serveur, identifiant du dispositif, etc...)



**Installation**

Cette procédure permet de créer une nouvelle installation à partir d'une carte vierge. Si la carte est déjà installée, il n'est pas nécessaire de refaire l'installation, passer directement à la configuration. 

* Télécharger l'image raspian lite depuis internet : 
  * [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/)

* Décompresser l'image sur une carte mémoire micro SD : 
  * Voir la [Procédure d'Installation officielle](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

* Placer la carte dans le Raspberry Pi et l'alimenter

* Se logger sur le pi (pi/raspberry) 

* Lancer l'outil de configuration du raspberry pi : 

    `sudo raspi-config`
    * Etendre le file system à toute la capacité de la carte
    * Activer la caméra
    * Dans les options avancées, activer SSH
    * Dans les options avancées, définir le hostname à master

* Redémarrer le Pi: 

    `sudo reboot`

* Se relogger sur le pi (pi/raspberry) 

* Tester une prise de vue : 

    `raspistill -vf -hf -o /home/pi/test.jpg`

* Génerer une clé ssh et NE PAS METTRE DE MOT DE PASSE : 

    `ssh-keygen`

* Définir la timezone : 

    `sudo nano /etc/timezone`
    * Europe/Paris

* Configurer l'interface réseaux filaire eth0 en mode static : 

    `sudo nano /etc/network/interfaces`

    * iface eth0 inet static
    * address 192.168.0.100
    * netmask 255.255.255.0

* Installer les paquets nécessaire à la connexion 3G : 

    `sudo apt-get install ppp usb-modeswitch usb-modeswitch-data wvdial`

* Rédémarrer le Pi et se relogger

* Lancer le script de configuration automatique du modem : 

    `sudo wvdialconf`

* Eteindre le Pi : 

    `sudo halt`

* Monter la carte SD dans un ordinateur hôte

* Récupérer (copier) la clé publique SSH (/home/pi/.ssh/) dans un fichier local id_rsa.pub (master.pub)

* Installer le script pigrows.sh dans /home/pi/pigrows.sh

* Adapter la configuration du script pigrows pour refléter l'installation locale

* Démonter la carte SD, la résintaller dans le Pi, démarrer et se relogger

* Automatiser le lancement du script pigrows au démarrage dans la crontab : 

    `sudo crontab -e`

    * @boot /home/pi/pigrows.sh

* S'assurer que le script pigrows.sh est bien executable : 

    `chmod 755 pigrows.sh`
