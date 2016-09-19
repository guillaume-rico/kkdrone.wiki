#summary telecommande hk t6a v2




# Introduction #

# Description #

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/HK_T6A_V2_top.PNG)

 * Throttle : Manette des Gaz
 * Yaw : Rotation autour de l'axe vertical
 * Pitch : Rotation sur l'axe perpendiculaire à l'axe d'avancement: Penche en avant ou en arrière
 * Roll : Rotation sur l'axe d'avancement: Penche à gauche ou à droite
 * VR A : Potentiomètre pour piloter le channel 5
 * VR B : Potentiomètre pour piloter le channel 6
 * SW A : Réduit l'amplitude de pitch et roll (Activé lorsque poussé vers l'avant de la télécommande)
 * SW B : Gaz à 0 (Activé lorsque poussé vers l'avant de la télécommande)

# Timmings #

La télécommande transmet l'information de la position des sticks au récepteur.
Celui-ci convertit l'information en créneaux dont la largeur positive est variable. Typiquement:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/HK_T6A_V2_recepteur_timing.PNG)

## Essais ##
Valeur mesurées à l'oscilloscope:

|| *Voie* || *Réglage* || *Durée impulsion positive* ||
|| Gaz || Min + Trim min || 1.116 ms ||
|| Gaz || Max + Trim max || 2 ms ||
|| Gaz || Trim || 0 --> 0.148 ms ||
|| Pitch || Min + Trim min|| 1.106 ms ||
|| Pitch || Centre + Trim centre  || 1.512 ms ||
|| Pitch || Max + Trim max || 1.980 ms ||
|| Pitch || Trim || 0 --> 0.18 ms ||

## Maximum ##
|| *Type* || *Durée impulsion positive* ||
|| Min Absolue || 1 ms ||
|| Max Absolue || 2 ms ||
|| Trim (A confirmer) || 0.15 ms ||

## Typique (trim au centre) ##
|| *Type* || *Durée impulsion positive* ||
|| Min typique || 1.075 ms ||
|| Centre typique || 1.5 ms ||
|| Max typique || 1.925 ms ||
|| Trim (A confirmer) || 0.15 ms ||