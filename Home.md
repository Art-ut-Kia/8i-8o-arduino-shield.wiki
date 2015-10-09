# **Welcome to the 8i-8o-arduino-shield wiki!**

This is an Arduino Uno shield intended to acquire 8 switches (for instance push-buttons) and to drive 8 lamps.

## Hardware description
The board was designed with Cadsoft Eagle. This is a two-layer PCB. The outlines are exactly the same than the Arduino Uno itself:

![PCB Eagle Design](https://github.com/Art-ut-Kia/8i-8o-arduino-shield/blob/master/Hardware%20%28Eagle%29/8i-8o_arduino_shield.png)

The shield is fitted with a power DC-supply jack that is to be connected to a wall main adapter (12V) to feed the lamps. The lamp driver is an [ULN2803](http://www.ti.com/lit/ds/symlink/uln2803a.pdf) that may sink up to 500mA per channel. The switches are diodes-or-wired with Arduino outputs so that a lamp directly lights when the relevant switch is pressed, without need to control it from the computer. 

First prototypes were ordered to Osh-Park:
![](https://github.com/Art-ut-Kia/8i-8o-arduino-shield/blob/master/Hardware%20%28Eagle%29/ArduinoShield_8i8o.JPG)
