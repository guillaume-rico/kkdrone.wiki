#summary mecanique


<wiki:toc max_depth="1" />

# Introduction #

Petit tutoriel pour le montage mécanique du drone

# Installation des moteurs #

L'assemblage proposée n'est pas très solide (mais suffit pour les premières heures de vol):

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_1.PNG)

Une fois que vous avez cassé les supports moteurs en carbone:
Après de nombreuses chutes, nous avons changé le montage des moteurs:
 # Pour chaque moteur, il est fournit une croix metallique qui se monte sur le dessous du moteur. Monter la croix sur le moteur (Des petites vis noires permettent le montage). 
 # L'objectif de cette deuxième étape est d'assembler la croix sur le profilé en aluminium. Il faut ajouter un trou dans chaque profilé. Puis assembler le bloc croix+moteur sur le profilé.

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_2.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_3.PNG)

# Intallation des ressorts #

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_4.PNG)

Les ressorts cassent ou s'éjecte très rapidement. Le top pour amortir les chutes est de caller de la mousse entre les deux éléments en carbone du pied.

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_5.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_6.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_7.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_8.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_9.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_10.PNG)

# Installation de la carte #
La fleche sur la KKmulticopter indique l'avant. L'avant doit être situé entre les deux pates rouges.

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_11.PNG)

# Motor wiring to KKmutlicopter board #

La numérotation des moteurs est:
 # Arriere gauche
 # Avant gauche
 # Arriere droite
 # Avant droite

|| Motor's ESC || Motor plug on the board ||
|| Motor 1 || M1 ||
|| Motor 2 || M2 ||
|| Motor 3 || M3 ||
|| Motor 4 || M4 ||
|| Not used || M5 ||
|| Not used || M6 ||

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_motor_num.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_13.PNG)

# Connection to receiver #

Avec deux jeux de câbles, il faut connecter le récepteur à la carte. L'alimentation du récepteur est faite par la carte.

|| Receiver plug || Board plug || Cable ||
|| CH1 || AIL || Cable 1 : black wire ||
|| CH2 || ELE || Cable 1 : red wire ||
|| CH3 || THR || Cable 1 : white wire ||
|| CH4 || RUDD || Cable 2 ||

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/meca_mount_14.PNG)

# Protections #

La carte électronique est relativement fragile : Elle n'aime pas les atterissage sur le dos! Il faut absolument mettre une protection autour de la carte.