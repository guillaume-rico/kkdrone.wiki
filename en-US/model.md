#summary Modélisation du quadcoptere




# Introduction #

Add your content here.


# Modélisation du quadcoptere #

Le quadcoptere peut être découpé 4 éléments pseudo-indépendants:
 * Gaz général : controle de la hauteur
 * Yaw : Controle de la rotation suivant l'axe Z
 * Roll : Avance, recule
 * Pitch : Gauche, droite  

Trois capteurs sont présents sur la carte. Se sont des capteur d'accélération angulaire:
Ils mesurent la différence de vitesse angulaire sur les trois axes.   

## Modélisation Roll & Pitch ##
L'objectif est d'obtenir l’accélération angulaire en fonction de la force exercée par les moteurs.
Pour trouver le lien, on utilise le principe fondadmental de la dynamique.

Le schéma ci-dessous représente le drone vu d'un des cotés:

A ajouter

  Masse de l’ensemble moteur-helice droit
  Masse de l’ensemble moteur-helice gauche
  Position angulaire
  Accélération angulaire

### Principe fondamental de la dynamique (en rotation) ###

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_pfd.PNG)


Soit un corps de moment d'inertie constant JΔ par rapport à l'axe de rotation (Δ), l'accélération angulaire subie par ce corps dans un référentiel galiléen est proportionnelle à la somme des moments des forces qu'il subit exprimés au point A, en projection sur (Δ), et inversement proportionnelle à son moment d'inertie.


### Calcul des moments d'inertie ###
#### Calcul du moment d’inertie des profilés ####
Considéré comme un rectangle plein:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_inertie_barre.PNG)

Avec :
 * M # masse des deux profilés
 * L # longueur du profilé vu de coté (Racine(2) X Longueur du profilé)

#### Moment d’inertie de l’ensemble moteur-hélice ####
Considéré comme un point:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_inertie_moteur.PNG)

Avec :
 * M # masse de 4 moteurs avec fixation, hélices, protection
 * L # longueur du profilé vu de coté (Racine(2) X Longueur du profilé)

#### Moment d’inertie du bloc central ####
Considéré comme un carré:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_inertie_bloc.PNG)

Avec :
 * M # masse du bloc
 * b # coté du bloc
 
#### Moment d’inertie Global ####

En conclusion le moment d'inertie global est :

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_inertie_global.PNG)


### Calcul des moment ###

Le schéma ci-dessous résume les forces présentes pour le calcul des moments.

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_schema.PNG)

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_force_pg.PNG) Force exercée par le poids des 2 ensembles moteur-helice gauches

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_force_pd.PNG) Force exercée par le poids des 2 ensemble moteur-helice droits

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_force_hg.PNG) Force exercée par les hélices situées à gauches

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_force_hd.PNG) Force exercée par les hélices situées à droites


#### Moment Hélice ####

Equation du moment créé par le la force de chacune des hélices:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_helice.PNG)

#### Moment Poids ####

Equation du moment créé par le poid de chaque moteur+hélice:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_poids.PNG)

Donc le moment des deux poids s’annule. De la même façon, le moment des barres est nul ainsi que le moment créé par le bloc central.


### Conclusion ###

En conclusion l'accélération angulaire peut s'exprimer de la façon suivante:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_pfd_conclusion.PNG)

## Modélisation Yaw ##
De la même façon que pour le roll ou le pitch, on souhaite déduire l'acellération angulaire
en fonction de la force des hélices.

Schéma:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_yaw_schema.PNG)

### Calcul des moments d'inertie ###
Le calcul des moments d'inertie est strictement le même que pour roll/pitch.

En conclusion le moment d'inertie global est :

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_moment_inertie_global.PNG)

### Calcul du moment central ###
Le poids n'entre pas en compte. Il ne reste plus que les moments créés par les accélérations des hélices.

Le moment central est égal à :
![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_yaw_moment.PNG)

### Conclusion ###

En conclusion l'accélération angulaire peut s'exprimer de la façon suivante:

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/regul_yaw_conclusion.PNG)

## Modélisation Gaz ##

# Type de régulation #