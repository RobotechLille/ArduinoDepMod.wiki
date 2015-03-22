ArduinoDepMod Wiki
==================
**Nota Bene :**
* _Work In Progress_, à ce jour (22/03/2015) le projet est en construction. Les fonctionalités non implémentées seront indiquées en italiques.
* La documentation est rédigée en français mais il est fort probable que des commentaires ou noms de variables soient en anglais dans le code source.

Description
-----------
ArduinoDepMod est un module de gestion du déplacement d'un robot développé pour la plateforme [Arduino Mega 2560](http://arduino.cc/en/Main/arduinoBoardMega2560).
Ce module est utilisable et configurable par une communication série.

L'objectif à termes est d'avoir un outils permettant de s'occuper des tâches de bas niveau d'un robot, comme la lecture des encodeurs, le calcul de l'odométrie, l'asservissement en vitesse des moteurs et pourquoi pas l'asservissement en déplacement (angle et distance) du robot.
Ce module est destiné à être utilisé comme esclave d'une carte gérant les aspects haut niveau de l'application du robot, comme par exemple une RaspberryPI. 

Fonctionalités
--------------
* **Timer**
* **PWM**
* _[Lecture encodeur](https://github.com/RobotechLille/ArduinoDepMod/wiki/Lecture-Encodeurs)_ (WIP)
* _Contrôle moteur_
* **Communication série**
* _Odometrie_
* _Pid_
* _Boucle d'asservissement de vitesse_
* _Boucle d'asservissement polaire_