#summary Analyse de la KK boards

= Introduction =

Petite revue de la KK board

= micro controlleur =
Atmega 168 PA

Lien vers la datasheet : http://www.atmel.com/Images/doc8161.pdf

= Gyrometre =
La carte et équipée de trois gyrometres. Ce sont des appareils capable de mesurer la vitesse angulaire.

La datasheet est disponbile à l'adresse suivante:
http://www.murata.com/products/catalog/pdf/s42e.pdf

La datasheet nous apprend les informations suivantes:
 * Sortie = 1.67 mV pour une vitesse angulaire nulle
 * Vitesse angualire maximum détectable 300°/s
 * Facteur d'échelle : 0.67mV/deg/sec
 * Temps de réponse : 20ms

Le constructeur conseille la mise en place de filtre.
 * Un filtre passe haut pour supprimer la composante continue qui peut varier en fonction de la température
 * Un filtre passe bas pour supprimer le bruit créé par le gyrometre (aux alentours de 30KHz)