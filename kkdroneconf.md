#summary One-sentence summary of this page.

# Introduction #
Cette page contient les réglages et autre configuration de notre firmware KKdrone.

# Téléchargement #

Le firmware est disponible à l'adresse suivante:  https://kkdrone.googlecode.com/svn/tags/release/v2.0/xcopter/kkdrone.hex

# Configuration #

## Min Max des gazs ##
 * Mettre le potentiomètre du yaw à 0 (Sans inverse des aiguilles d'une montre)
 * Mettre les gazs à fond sur la télécommande
 * Brancher la batterie
 * Attendre que la LED clignote 3 fois
 * Attendre que la phase d’initialisation des ESCs est terminé (Les bips généré par les ESCs doit être constante. Voir doc ESC)
 * Baisser les gazs à 0
 * Attendre que les ESCs est pris en compte le nouveau min/max
 * Vous avez maintenant la main sur les gazs des quattre moteurs.
 * Débrancher

## Stick Centering ##
 * Mettre le potentiomètre du pitch à 0 (Sans inverse des aiguilles d'une montre)
 * Centrer les trims
 * Brancher la batterie
 * Attendre que la LED clignote 4 fois
 * Débrancher

## Inversion Gyro ##
 * Mettre le potentiomètre du roll à 0 (Sans inverse des aiguilles d'une montre)
 * Brancher la batterie
 * Attendre que la LED clignote 5 fois
 * Pousser le stick dans la direction du Gyro a inverser
 * La LED clignotte à l'infini
 * Débrancher

## Remise à zéro de la configuration ##
 * Mettre les 3 potentiomètre à 0 (Sans inverse des aiguilles d'une montre)
 * Attendre que la LED clignote 6 fois
 * Débrancher

## Réglage des potars ##
Configuration standard:
 * Yaw  25
 * Pitch 50
 * Roll 25

Sur un drone plus lourd
 * Yaw  50
 * Pitch 50
 * Roll 50

# Armement / Désarmement #
## Armement ##
En bas à droite

## Désarmement ##
En bas à gauche