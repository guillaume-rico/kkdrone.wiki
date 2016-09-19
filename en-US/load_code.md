#summary Chargement du code




# Introduction #

Cette page permet de charger le firmware dans la KK board

# Le soft #
Le soft pour télécharger le firmware dans la carte:

http://lazyzero.de/en/modellbau/kkmulticopterflashtool

# USBASP #
Le programmateur fourni avec kit est un USBASP. <br>
##Mac##
 Aucun driver spécifique requis.Aucun problème ça marche nikel avec mas os X 10.6.8 

## Linux ##
 Aucun driver spécifique requis.(Non testé)
## Windows ##
Pour Windows, c'est la galere. 
Personnellement je suis en windows 7 64bit et c'est sur ce pc que j'ai le plus galéré, apres windows xp, vista...32 et 64bit , ce drivers marche et c'est la fête!
Suivre le tuto suivant :

1.Récupérer le drivers 1.2.6.0 chez :
http://sourceforge.net/projects/libusb-win32/files/libusb-win32-releases/ 

2.Brancher votre USBasp:
si possible, sauter l'installation auto.
ouvrir votre gestionnaire de périphérique et repérer votre périphérique usb(cela vous servira pour la suite)

3.Création des drivers :
exécuter inf-wizard.exe qui se trouve dans le dossier bin

Ne sélectionner aucune des propositions et cliquer suivant

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/2eme_page_wizard.PNG)

Dans "device name", mettre un nom pour ce nouveau périphérique, par exemple USBasp

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/3eme_page_wizard.PNG)

Sélectionner un nouveau dossier pour la création des drivers qui vont bien

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/4eme_page_wizard.PNG)

Cliquer sur Done:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/5eme_page_wizard.PNG)


4.Installation les nouveaux drivers:
ouvrir votre gestionnaire de périphérique et repérer votre périphérique usb

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/1eme_page_installationusbasp.PNG)

Demander à mettre a jour le pilote avec "rechercher un pilote sur mon ordinateur"

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/2eme_page_installationusbasp.PNG)

Puis, choisir parmi une liste de pilotes

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/3eme_page_installationusbasp.PNG)

Cliquer sur disque fourni (attention sur la capture j'ai déjà USBasp en modèle car déjà installé sur une des entrées usb de mon pc)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/4eme_page_installationusbasp.PNG)

Parcourir les dossier pour pointer sur le fichier .inf créé précédemment(dans le fameux dossier créé en 3. qu'on se demandait à quoi il servait !)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/5eme_page_installationusbasp.PNG)

Installer les pilotes tout de même malgré les messages

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/6eme_page_installationusbasp.PNG)

Et....c'est tout bon! 

Connecter l'USBasp avec votre copter.

ATTENTION : Ne pas brancher la batterie par contre le fil rouge doit être branché à l'usbasp. Si les deux sont branché sur la carte (batterie + fil rouge de l'USBasp) ca va la griller!

# Download #

Une fois le soft téléchargé, cliquer sur : kkMulticopterFlashTool_SERIAL.cmd

Sélectionner le type: XCopter

Sélectionner le firmware désiré (V4.7 KK --> version normale)

Ça doit ressembler à ça:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/flashtool_conf.PNG)


Cliquer sur le bouton vert avec un petit homme qui court et ça doit marcher.


Si vous avez une erreur du style: 

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/flashtool_error_1.PNG)

Débrancher l'USBasp puis le rebrancher tout en ayant flashtool ouvert. Puis rééssayer.