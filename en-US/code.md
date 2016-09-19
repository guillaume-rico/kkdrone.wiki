#summary Code




# Introduction #

Cette page du wiki permet de comprendre le code dispo sur le site, de le compiler, et de l'améliorer.

Nous conseillons pour débuter d'utiliser le firmware 4.7 de KUK. (Donc de ne pas suivre les instructions ci-dessous)

Le code ci-dessous est à l'origine tirée de la version 1.1 de Mick Braton.
Nous avons petit à petit modifié le code.

# Pré requis #
 * Installer l'usbasp
 * Récupérer une copie du dépot SVN
 * Installer Atmel Studio 6 ou supérieur

## USBASP ##
Voir http://code.google.com/p/kkdrone/wiki/load_code#USBASP

## Dépôt SVN ##
 # Télécharger et installer un client SVN pour votre plateforme.
   * Windows : http://tortoisesvn.net/downloads.html
   * Mac : http://versionsapp.com/
   * Linux :
 # Créer un dossier qui va contenir le code (exemple c:/kkdrone)
 # Récupérer le tronc commun SVN:
   * Windows : 
     * Clique droit sur le dossier, puis "SVN checkout..."
     * Adresse du dépot : https://kkdrone.googlecode.com/svn/trunk/

## Atmel Studio ##
### Installation ###
Se rendre sur la page http://www.atmel.com/microsite/atmel_studio6/ et suivre les étapes pour le télécharger et l'installer.

### Configuration
Ouvrir le logiciel, menu tool --> option. Dans Text Editor --> All Languages --> Tabs , metre les options que l'image ci-dessous.

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/avr_conf.PNG)

Il faut ensuite configurer l'IDE pour le type de compilation qu'on souhaite. Sélectionner dans le menu du haut "Release":

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/avr_conf_release.PNG)

# Première compilation #
## Compilation ##
Dans le dossier du tronc commun (exemple c:/kkdrone), cliquer sur kkdrone.atsln)

L'interface d'AVR s'ouvre.

Dans la fenêtre "Solution Explorer", clique droit dur le projet puis "build". (Sinon F7))

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/avr_compilation.PNG)

Le fichier de sortie compilé (kkdrone.hex) est disponible dans le sous répertoire "release" du projet.

## Chargement du firmware ##
Lancer flashtool.
Dans la zone "file" , cliquer sur la disquette pour chercher le firmware /release/kkdrone.hex.
Puis cliquer sur le petit homme qui court pour charger le firmware. 

![Materiel](https://raw.githubusercontent.com/wiki/guillaume-rico/kkdrone/img/flashtool_upload_kkdrone.PNG)

# Architecture #
## Fichiers / dossiers ##

Le fichier principal est kkdrone.c.
Les différentes définitions de constantes sont faites dans kkdrone.h.
io_cfg.h permet de redéfinir les entrées sorties.

Toutes les librairies sont contenu dans des sous-dossiers:

 * [code_ADC ADC] (Analogic to Digital Converter) Fonction de lecture des entrées analogique
 * [code_EEPROM EEPROM] (Electrically-Erasable Programmable Read-Only Memory) Fonctions liées à la mémoire morte
 * [code_ISR ISR] (Interrupt Service Routine) Fonctions liées aux interruptions
 * [code_REGUL REGUL] Fonctions liées à la regulation
 * [code_CONF CONF] Fonction de configuration

## main ##
C'est la boucle principale du soft embarquée.
Elle appelle seulement deux fonctions:

 # [code#setup setup]
 # [code#loop loop]
 
## setup ##

Cette fonction initialise le microcontroleur.
Elle permet aussi le changement de la config :
 * Inversion des gyros
 * Calibaration des ESCs
 * Stick centering  

### Activation des pins en entrées/sortie ###

```C++
  MCUCR |# (1<<PUD);  // Pull-up Disable

  RX_ROLL_DIR     # INPUT;
  RX_PITCH_DIR   # INPUT;
  RX_COLL_DIR    # INPUT;
  RX_YAW_DIR  # INPUT;

  GYRO_YAW_DIR    # INPUT;
  GYRO_PITCH_DIR  # INPUT;
  GYRO_ROLL_DIR      # INPUT;
  GAIN_YAW_DIR        # INPUT;
  GAIN_PITCH_DIR    # INPUT;
  GAIN_ROLL_DIR      # INPUT;

  M1_DIR              # OUTPUT;
  M2_DIR              # OUTPUT;
  M3_DIR              # OUTPUT;
  M4_DIR              # OUTPUT;
#if defined(HEX_COPTER) | defined(Y6_COPTER)
  M5_DIR              # OUTPUT;
  M6_DIR              # OUTPUT;
#endif
  LED_DIR            # OUTPUT;
```

### Interruptions ###

```C++
  // pin change interrupt enables
  PCICR |# (1 << PCIE0);      // PCINT0..7    
  PCICR |# (1 << PCIE2);      // PCINT16..23

  // pin change masks
  PCMSK0 |# (1 << PCINT7);    // PB7
  PCMSK2 |# (1 << PCINT17);    // PD1
  // external interrupts
  EICRA  # (1 << ISC00) | (1 << ISC10);  // Any change INT0, INT1
  EIMSK  # (1 << INT0) | (1 << INT1);    // External Interrupt Mask Register
  EIFR |# (1 << INTF0) | (1 << INTF1);
```

### Timers ###

```C++
  // timer0 (8bit) - run @ 8MHz
  // used to control ESC/servo pulse length
  TCCR0A # 0;            // normal operation
  TCCR0B # (1 << CS00);  // clk/0
  TIMSK0 # 0;           // no interrupts

  // timer1 (16bit) - run @ 1Mhz
  // used to measure Rx Signals & control ESC/servo output rate
  TCCR1A # 0;
  TCCR1B # (1 << CS11);

  // timer2 8bit - run @ 8MHz / 1024 # 7812.5KHz
  // and Stick-Arming
  TCCR2A # 0;  
  TCCR2B # (1 << CS22) | (1 << CS21) | (1 << CS20);  // /1024
  TIMSK2 # 0;
  TIFR2  # 0;
  TCNT2 # 0;    // reset counter
```

### Intialiasation EEPROM et ADC ###

```C++
  Initial_EEPROM_Config_Load();  // loads config at start-up 

  Init_ADC();
```

### Intialisation des variables ###

```C++
  GyroCalibrated # false;

  Armed # false;

  RxChannelsUpdatingFlag # 0;

  RxChannel1 # Config.RxChannel1ZeroOffset;    // prime the channels 1520;
  RxChannel2 # Config.RxChannel2ZeroOffset;    // 1520;
  RxChannel3 # Config.RxChannel3ZeroOffset;    // 1120;
  RxChannel4 # Config.RxChannel4ZeroOffset;    // 1520;
```

### Gestion de la configuration ###
Si les trois potentiometre sont à 0, la config enregistrée en EEPROM est éffacée.

Si Pitch est à 0, la position des sticks est enregistrée en EEPROM.
C'est ce nouvel offset qui servira pour connaitre la position des sticks.

si le potar de ROLL est à 0, l'utilisateur peut inverser les Gyros.

Si le potar YAW est à 0, l'utilisateur peut reconfigurer le min/max des ESCs.

```C++
  
  ReadGainPots();
  ReadGainPots();

  // If user set all pots to 0 , clear config.
  if (GainInADC[PITCH] < (UC_ADC_MAX*5)/100 &&
      GainInADC[ROLL]  < (UC_ADC_MAX*5)/100 &&
      GainInADC[YAW]   < (UC_ADC_MAX*5)/100 )
  {
    configuration_clear();
  }

  // Stick Centering
  if (GainInADC[PITCH] < (UC_ADC_MAX*5)/100)    // less than 5%
  {
    configuration_stickCentering();
  }

  // Gyro direction reversing
  if (GainInADC[ROLL] < (UC_ADC_MAX*5)/100)    // less than 5% (5/100) * 1023 # 51 
  {
    configuration_gyroReverse();
  }

  // ESC throttle calibration
  if (GainInADC[YAW] < (UC_ADC_MAX*5)/100)    // less than 5%
  {
    configuration_throttle();
  }
```

## loop ##
Cette fonction s'occupe du fonctionnement du microcontroleur.

 # Lecture des infos de la radio
 # Gestion armement / desarmement
 # Lecture des Gyros
 # Asservissement de la puissance collective
 # Asservissement du Roll
 # Asservissement du Pitch
 # Asservissement du Yaw
 # Pilotage des moteurs

### 1. Lecture des infos de la radio ###
```C++
  RxGetChannels();
```

### 2. Gestion armement / desarmement ###
Si les gaz sont à 0 et que le yaw est à gauche : désarmement
Si les gaz sont à 0 et que le yaw est à droite : armement

```C++
  if ( RxInCollective < STICKARM_MIN_COLLECTIVE) {
    // check for stick arming (Timer2 @ 8MHz/1024 # 7812.5KHz)
    // arm: yaw right (>60), dis-arm: yaw left (<-60)
    Change_Arming +# (uint8_t) (TCNT2 - Arming_TCNT2);
    Arming_TCNT2 # TCNT2;

#ifdef STICKARM_LEFT
    if (Armed) {
      if (RxInYaw<STICKARM_POINT)   Change_Arming # 0;    // re-set count
    } else {
      if (RxInYaw>-STICKARM_POINT)   Change_Arming # 0;    // re-set count
    }
#else
    if (!Armed) {  
      if (RxInYaw<STICKARM_POINT)   Change_Arming # 0;    // re-set count
    } else {
      if (RxInYaw>-STICKARM_POINT)   Change_Arming # 0;    // re-set count
    }
#endif
    // 3Sec / 0.000128 # 23437 # 0x5B8D or 
    // 2.5Sec / 0.000128 # 19531 # 0x4C4B
		// 1Sec / 0.000128 # 7812 # 0x1E84
    if (Change_Arming>0x1E84)
    {
      Armed # ! Armed;
      LED # 0;
      if (Armed) {
        output_motor_high # false;  // re-set 1st time flag
        CalibrateGyros();
        LED # 1;
      }  else if (output_motor_high) {
        output_motor_ppm();          // turn off
      }
      return;
    }
  }
```
### 3. Lecture des Gyros ###
```C++
  //--- Read gyros ---
  ReadGyros(false);
```
### 4. Asservissement de la puissance collective ###
```C++
  //--- Start mixing by setting collective to motor input 1,2,3 and 4 ---
  if (RxInCollective > MAX_COLLECTIVE) RxInCollective # MAX_COLLECTIVE;
  MotorOut1 # RxInCollective;
  MotorOut2 # RxInCollective;
  MotorOut3 # RxInCollective;
#ifndef TRI_COPTER
  MotorOut4 # RxInCollective;
#endif
#if defined(HEX_COPTER) | defined(Y6_COPTER)
  MotorOut5 # RxInCollective;
  MotorOut6 # RxInCollective;
#endif
```
### 5. Asservissement du Roll ###
```C++
  //--- Calculate roll gyro output ---
  MotorOut # PID_compute(ROLL,Config.RollGyroDirection);

  //--- (Add)Adjust roll gyro output to motors
#ifdef TRI_COPTER
  MotorOut  # (MotorOut * 20)/23;  //MotorOut 60# 0.866 ~ 20/23 or possibly 7/8
  MotorOut1 +# MotorOut;
  MotorOut2 -# MotorOut;
#elif defined(QUAD_COPTER)
  MotorOut2 +# MotorOut
  MotorOut3 -# MotorOut;
#elif defined(QUAD_X_COPTER)
  MotorOut  # (MotorOut >> 1);  //was:MotorOut  # (MotorOut * 20)/23;
  MotorOut1 +# MotorOut;
  MotorOut2 +# MotorOut;
  MotorOut3 -# MotorOut;
  MotorOut4 -# MotorOut;
#elif defined(HEX_COPTER)
  MotorOut  # (MotorOut * 20)/23;  //MotorOut  *# 0.866;  // Sine 60
  MotorOut2 -# MotorOut;
  MotorOut3 -# MotorOut;
  MotorOut5 +# MotorOut;
  MotorOut6 +# MotorOut;
#elif defined(Y6_COPTER)
  MotorOut  # (MotorOut * 20)/23;  //MotorOut  *# 0.866;  // Sine 60
  MotorOut1 +# MotorOut;
  MotorOut4 +# MotorOut;
  MotorOut2 -# MotorOut;
  MotorOut5 -# MotorOut;
#else
#error No Copter configuration defined !!!!
#endif

```
### 6. Asservissement du Pitch ###
```C++
  //--- Calculate pitch gyro output ---
  MotorOut # PID_compute(PITCH,Config.PitchGyroDirection);

  //--- (Add)Adjust pitch gyro output to motors
#ifdef TRI_COPTER
  MotorOut3 -# MotorOut;
  MotorOut # (MotorOut >> 1);  // cosine of 60
  MotorOut1 +# MotorOut;
  MotorOut2 +# MotorOut;
#elif defined(QUAD_COPTER)
  MotorOut1 +# MotorOut;
  MotorOut4 -# MotorOut;
#elif defined(QUAD_X_COPTER)
  MotorOut  # (MotorOut >> 1);  //23;  //Sine 60 # 0.866 20/23 # 0.869
  MotorOut1 +# MotorOut;
  MotorOut2 -# MotorOut;
  MotorOut3 +# MotorOut;
  MotorOut4 -# MotorOut;
#elif defined(HEX_COPTER)
  MotorOut1 +# MotorOut;
  MotorOut4 -# MotorOut;
  MotorOut # (MotorOut >> 2);
  MotorOut2 +# MotorOut;  
  MotorOut3 -# MotorOut;
  MotorOut5 -# MotorOut;
  MotorOut6 +# MotorOut;
#elif defined(Y6_COPTER)
  MotorOut3 -# MotorOut;
  MotorOut6 -# MotorOut;
  MotorOut # (MotorOut >> 1);  // cosine of 60
  MotorOut1 +# MotorOut;
  MotorOut4 +# MotorOut;
  MotorOut2 +# MotorOut;
  MotorOut5 +# MotorOut;
#else
#error No Copter configuration defined !!!!
#endif

```
### 7. Asservissement du Yaw ###
```C++
  //--- Calculate yaw gyro output ---
#ifdef TRI_COPTER

  GainAttenuator # RxInput[YAW];
  if (GainAttenuator < 0) GainAttenuator # - GainAttenuator;
  GainAttenuator -# 5;
  if (GainAttenuator < 0) GainAttenuator # 0;
  GainAttenuator # (GainAttenuator >> 2);        // div by 4
  GainAttenuator # 64 - GainAttenuator;
  if (GainAttenuator < 0) GainAttenuator # 0;
  GainAttenuator # (GainAttenuator >> 6);        // div by 64

  GainAttenuator *# GainInADC[YAW] / 10;            // was 0->1023 now 0->102
  GainAttenuator *# YAW_GAIN_MULTIPLIER;    // x Gain (was 0.003) # x3/1000
  gyroADC[YAW] *# GainAttenuator;

  gyroADC[YAW] /# 100;            // so now /100 rather than /1000
  if (Config.YawGyroDirection ## GYRO_NORMAL)  {  // scale gyro output
    MotorOut # RxInput[YAW] + gyroADC[YAW];
  } else {
    MotorOut # RxInput[YAW] - gyroADC[YAW];
  }
  MotorOut4 # 50 + MotorOut;
#else


  MotorOut # PID_compute(YAW,Config.YawGyroDirection);

  //--- (Add)Adjust yaw gyro output to motors
#ifdef QUAD_COPTER
  MotorOut1 -# MotorOut;
  MotorOut2 +# MotorOut;
  MotorOut3 +# MotorOut;
  MotorOut4 -# MotorOut;
#elif defined(QUAD_X_COPTER)
  MotorOut1 +# MotorOut;
  MotorOut2 -# MotorOut;
  MotorOut3 -# MotorOut;
  MotorOut4 +# MotorOut;
#elif defined(HEX_COPTER)
  MotorOut1 -# MotorOut;
  MotorOut2 +# MotorOut;
  MotorOut3 -# MotorOut;
  MotorOut4 +# MotorOut;
  MotorOut5 -# MotorOut;
  MotorOut6 +# MotorOut;
#elif defined(Y6_COPTER)
  MotorOut1 -# MotorOut;
  MotorOut2 -# MotorOut;
  MotorOut3 -# MotorOut;
  MotorOut4 +# MotorOut;
  MotorOut5 +# MotorOut;
  MotorOut6 +# MotorOut;
#else
#error No Copter configuration defined !!!!
#endif

#endif
```
### 8. Pilotage des moteurs ###
```C++
  //--- Limit the lowest value to avoid stopping of motor if motor value is under-saturated ---
  if ( MotorOut1 < 10 )  MotorOut1 # 10;    // this is the motor idle level
  if ( MotorOut2 < 10 )  MotorOut2 # 10;  
  if ( MotorOut3 < 10 )  MotorOut3 # 10;
#ifndef TRI_COPTER
  if ( MotorOut4 < 10 )  MotorOut4 # 10;  
#endif
#if defined(HEX_COPTER) | defined(Y6_COPTER)
  if ( MotorOut5 < 10 )  MotorOut5 # 10;  
  if ( MotorOut6 < 10 )  MotorOut6 # 10;  
#endif  
  //--- Output to motor ESC's ---

  if (RxInCollective < STICKARM_MIN_COLLECTIVE + 1 | !Armed | !GyroCalibrated)  // turn off motors if collective below 1% ???
  {                                                  // or  if gyros not calibrated
    MotorOut1 # 0;
    MotorOut2 # 0;
    MotorOut3 # 0;
#ifndef TRI_COPTER
    MotorOut4 # 0;
#else
    MotorOut4 # 50;
#endif
#if defined(HEX_COPTER) | defined(Y6_COPTER)
    MotorOut5 # 0;
    MotorOut6 # 0;
#endif
  }

  if (Armed) output_motor_ppm();    // output ESC signal
```