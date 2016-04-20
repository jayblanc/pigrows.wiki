### PiGrows Master

** Installation **

Si la carte est déjà installée, il n'est pas nécessaire de refaire l'installation, passer directement à la configuration. Cette procédure permet de créer une nouvelle installation à partir d'une carte vierge.

* Télécharger l'image raspian lite depuis internet : 
  * [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/)
* Décompresser l'image sur une carte mémoire micro SD : 
  * Voir la [Procédure d'Installation officielle](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)
* Placer la carte dans le Raspberry Pi et démarrer (alimenter)
* Se logger sur le pi (pi/raspberry)
* Lancer l'outil de configuration du raspberry pi : `sudo raspi-config`
  * Etendre le file system à toute la capacité de la carte
  * Activer la caméra
  * Dans les options avancées, activer SSH
  * Dans les options avancées, définir le hostname à master
* Redémarrer : `sudo reboot`


** Configuration **

** Usage **