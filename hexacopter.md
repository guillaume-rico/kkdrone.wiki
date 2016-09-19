#summary The building of an hexacopter for kkdrone

= Sum up =
<wiki:toc max_depth="3" />

= Introduction =

The aim of this page is to present my version of an hexaCopter. The first question is why an hexa ... ? the multiple answers are :
- different than a quad
- more stable
- more powerful ( my objective is to embbed telemetry, camera and ... lights ;) )
...

All of the parts and references presented in this article are given as an example. *At this time the article is not complete*

The following chapters presents all the parts you need for an hexacopter, then the software and how to generate it, the building of the drone, and finaly all the tests before flying.

Most of the parts are bougth on the same site : hobbyking.com ( not the best material 
but the less price for beginning )
Remenber : All things you buy in a 


For helping the size of the drone, I use a very good web calculator : [http://www.ecalc.ch/xcoptercalc.htm?ecalc&lang=fr http://www.ecalc.ch/calcinclude/logo/p_ecalclogo.gif]

There's also a helpful site for all their motor's tests : [http://www.bungymania.com/bmdb.php http://www.bungymania.com/imageshome/iconeshome/bungylogo.png]

= Parts =

In this section, I present the whole hardware material for my Hexacopter

== Frame ==
The frame I use is the turnugy talon v1.0 proposed by hobbyking

[http://www.hobbyking.com/hobbyking/store/__23790__Turnigy_Talon_Hexcopter_V1_0_Carbon_Fiber_Frame_625mm.html http://www.hobbyking.com/hobbyking/store/catalog/23790-3.jpg]

The built of this frame isn't very difficult, but you must have the right tools ( I bougth a little tool set in a french hardware store : casto. [http://www.castorama.fr/store/Pochette-32-tournevis-de-precision-MAC-ALLISTER-prod8550006.html?navAction=push&navCount=3 http://www.castorama.fr/images/products/h/h_592399.jpg] )

== Motors ==

I choose those ones :
[http://www.hobbyking.com/hobbyking/store/__35759__NTM_Prop_Drive_Series_35_30_1100kv_380w_DE_Warehouse_.html http://www.hobbyking.com/hobbyking/store/catalog/NTM3530-1100-thumb%281%29.jpg], I recommand you to buy the Accessory Pack http://www.hobbyking.com/hobbyking/store/catalog/acc-pack.jpg

== ESCs ( Speed controllers ) ==

As the motor curves indicate a max of 42 A ( with 4S lipo, only 36 A with 3S ), I choose an ESC with a security margin :
[http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=12191 http://www.hobbyking.com/hobbyking/store/catalog/TST-BEC45A-Thumb%281%29.jpg]

Here you can also buy the programming card : http://www.hobbyking.com/hobbyking/store/catalog/sbec-12192.jpg

remenber : I need an ESC for each motor

== Propellers ==

I choose 10*4.7 propellers :
[http://www.hobbyking.com/hobbyking/store/__20864__1047SF_Combo_1047SF_R1047SF_3_Standard_3_Counter_Rotating_Per_Bag_.html http://www.hobbyking.com/hobbyking/store/catalog/074000007_t.jpg]

the good point is that the bag contens also rotating and counter rotating propellers.
The bad point is the hole is too small for the motor's accessory pack  so you need to drill the axis

as said previously propeller are consumables ( actually, I've broken 60 to 70 propeller ) so buy spare propellers. and do not buy the most expensive ones.

An other solution is to find a reseller near you, in grenoble city there's flash RC :

[http://www.flashrc.com/flash_rc/9400-paire_helices_10x45_plastique_bleu.html http://www.flashrc.com/images/produits/9400/PROP_845_BLEU-med.jpg]
[http://www.flashrc.com/flash_rc/9403-paire_helices_10x45_plastique_rouge.html http://www.flashrc.com/images/produits/9403/PROP_845_ROUGE-med.jpg]
[http://www.flashrc.com/flash_rc/9404-paire_helices_10x45_plastique_vert.html http://www.flashrc.com/images/produits/9404/PROP_845_VERT-med.jpg]
[http://www.flashrc.com/flash_rc/9401-paire_helices_10x45_plastique_jaune.html http://www.flashrc.com/images/produits/9401/PROP_845_JAUNE-med.jpg]
[http://www.flashrc.com/flash_rc/9402-paire_helices_10x45_plastique_orange.html http://www.flashrc.com/images/produits/9402/PROP_845_ORANGE-med.jpg]

And blue, red, yellow, orange or green it's funny ( and the same price )

== Flight controller ==

There is a lot of kind of kk flight controller ( HK, KK, blueboard, blackboard, flycam ... )

I choose this one :
[http://www.hobbyking.com/hobbyking/store/__21977__HobbyKing_Multi_Rotor_Control_Board_V3_0_Atmega328_PA_.html http://www.hobbyking.com/hobbyking/store/catalog/QUAD_CON32K_thumb%281%29.jpg]

The negative point of this flight controller are the 

And to program this card : you need an USBasp 
[http://www.hobbyking.com/hobbyking/store/__21321__USBasp_AVR_Programming_Device_for_ATMEL_proccessors.html http://www.hobbyking.com/hobbyking/store/catalog/21321%281%29-thumb.jpg] 


== Batteries ==

There are multiple possibilities for the choice of the battery(ies) : 1 big battery or 2.




=== Battery charger ===
For battery charging, you need a battery charger. As I bought 4 batteries, I choose a battery which could recharge 4 batteries at a time of different kinds. [http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=15986 http://www.hobbyking.com/hobbyking/store/catalog/HK4B6-Thumb.jpg] and it's power supply [http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=13765 http://www.hobbyking.com/hobbyking/store/catalog/TGY20PRO_t.jpg]
 
== Cable/power distro/connectors ==
In this section 


== R/C system ==
As I want 

http://www.hobbyking.com/hobbyking/store/catalog/Mready-01_t.jpg


= Software =

== Environnement ==
=== Host ===
I work on ubuntu 64b distro 

=== IDE ===
Eclipse is my IDE, with the appropriate plugins (cdt, svn ... )

=== Cross Compiler ===
The cross-compiler is avr-gcc 4.7

=== flash tool ===
for downloading, I use the kkmulticopterflashtool 0.72 with a 64 bits avrdude version

== On board software ==
For sure kkdrone lastest version

= Building the Hexa =

= tests before fly =