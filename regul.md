#summary régulation




# Régulation #

## Introduction ##

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_global_schema.PNG)

Différente notation trouvée sur le web:
|| *Qui* || *Entrée* || *Erreur* || *Commande* || *Mesure* ||
|| Nous, Wikipedia Fr || E || Epsilon || U || S ||
|| Wikipedia En || SP (Set Point) || e || u ou MV || PV (Process Value) ||
|| Bestune || SP || e || CO || PV ||

## Régulation P ##

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_P_schema.PNG)

L'équation temporelle correspondante est la suivante:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_p_time.PNG)

## Régulation PI ##

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_PI_schema.PNG)

L'équation temporelle correspondante est la suivante:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_pi_time.PNG)

## Régulation PID ##

Ci-dessous, le schéma d'un PID parallèle. (Il existe d'autres types de PID, http://www-hadoc.lag.ensieg.inpg.fr/hadoc/discret/liens/pidstr.htm)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_PID_schema.PNG)

L'équation correspondant au contrôleur PID parallèle est la suivante:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_pid_time.PNG)

Si on dérive les deux cotés, on obtient:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_pid_time_derive.PNG)

En remplaçant la dérivée par une approximation basée sur la différence (T correspond au temps entre deux calculs):

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_pid_time_z.PNG)

En simplifiant on obtient l'équation suivante:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_pid_time_z_A.PNG)

La plupart des contrôleur industriels utilisent l'équation suivante (Type B). 
Dans celle-ci, la partie commande a été enlevée du terme D:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_pid_time_z_B.PNG)

Certains vont plus loin en proposant d'enlever la partie commande du terme P (Type C):

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_formula_pid_time_z_C.PNG)

# Filtrage #

La sortie du capteur représente la vitesse angulaire. Le constructeur donne dans sa datasheet les deux types de bruits qui peuvent perturber notre mesure:
 * Une composante continu qui peut varier en fonction de la temperature. 
 * Un bruit créer par le gyrometre (Environ 30kHz)

L'objectif du filtrage est de supprimer ces deux bruits.

On considère que la composante continu ne varie pas de façon significative durant la durée d'un vol.

## Filtrage passe bas ##
L'objectif du filtre passe bas est de supprimer le bruit créé par le gyrometre à sa fréquence de résonnance (30.8kHz ou 32.2kHz)

Il exists différents type de filtre, qui peuvent être classé en deux catégories:
 * Filtre à réponse finie (RIF)
 * Filtre à réponse infinie (RII)

Le filtre étudié ci-dessous est un filtre Butterworth du second ordre. Cette étude est tiré de la page [http://herve.boeglen.free.fr/Tsignal/chapitre4/chapitre4.htm suivante].

Equation du filtre (puis dénormalisation):
![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/filtre_butt_formula1.PNG)


Après la transformation bilinéaire :
![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/filtre_butt_formula2.PNG)

Il existe plusieurs structures permettant d'implementer un filtre RII.

La structure que nous utiliserons est la suivante:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/filtre_butt_schema.PNG)

Nous avons besoin de 5 coeficients que l'on peut déduire des équations précédentes:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/filtre_butt_formula3.PNG)

Application numérique

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/filtre_butt_formula4.PNG)

# Implémentation #

Le schéma générale de l'implémentation est le suivant:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_schema.PNG)

Chacun des blocs du schéma est décrit ci-dessous.

## Commande ##
Le bloc commande s'assure de mesurer la commande transmise par le recpeteur et de la formatter correctement.

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_commande_schema.PNG)

L'offset est sauvegarder dans l'EEPROM. L'utilisateur à la possibilité de redéfinir l'offset en utilisant la procédure "Stick Centering". Le zéro de chaque stick est enregistrée en EEPROM

La mesure de largeur d'impulsion positive est réalisée avec l'utilisation des interruptions.

Les valeurs finales sont sauvegardée dans le vecteur RxImput.

## Capteur ##
L'objectif du bloc capteur est de mesurer la valeur d'accélération angulaire fournit par les accélérometres.

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_capteur_schema.PNG)

La valeur GyroZero est initialisée à l'armement du copter. C'est la moyenne de 32 lectures de l'accélérometre.

Les valeurs finales sont enregistrées dans le vecteur GyroADC.

# Liens #
Définitions des types B et C : http://bestune.50megs.com/typeABC.htm

Implémentation d'un PID : http://bestune.50megs.com/piddesign.htm

http://pid12.ing.unibs.it/Hagglund.pdf