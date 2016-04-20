### PiGrows Master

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


**Configuration**

**Usage**