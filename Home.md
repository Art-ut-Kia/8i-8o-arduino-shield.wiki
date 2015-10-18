# ** The 8-input 8-output arduino shield **

This is an Arduino Uno shield intended to acquire 8 switches (for instance push-buttons) and to drive 8 lamps (LEDs or relays or whatever).

## Hardware description
The board is designed with Cadsoft Eagle. This is a two-layer PCB. The outlines are the same than the Arduino Uno itself:

![PCB Eagle Design](https://github.com/Art-ut-Kia/8i-8o-arduino-shield/blob/master/Hardware%20%28Eagle%29/8i-8o_arduino_shield.png)

The shield is fitted with a DC power supply jack that is to be connected to a wall main adapter (12V) to feed the lamps.

The lamp driver is an [ULN2803](http://www.ti.com/lit/ds/symlink/uln2803a.pdf) that may sink up to 500mA per channel. This chip also provides overvoltage clamping to the power supply, hence allowing inductive loads as relays.

The switches are diodes-or-wired with Arduino outputs so that a lamp is directly turned on when the relevant switch is pressed, without need to control it from the computer.

The switches and lamps are connected to the shield via a ribbon cable. This permits an easy disconnection of the arduino+shield from the target application.

First prototypes were ordered from [Osh-Park](https://oshpark.com/shared_projects/p7HPvaKb) :
![](https://github.com/Art-ut-Kia/8i-8o-arduino-shield/blob/master/Hardware%20%28Eagle%29/ArduinoShield_8i8o.JPG)

## Software

Two arduino sketches are proposed:

- An ASCII version permits some tests directly with Windows Hyperterminal. No need to write any SW at PC
  side to begin the tests of the target application. The lampes 1..8 are turned on by sending an uppercase
  character ('A' to 'H'). 
  The relevant commands to estinguish the lamps are the corresponding lowercase characters ('a' to 'h').
  On reception of the '?' character, the arduino sends an 8-char string made of 1's and 0's and terminated by
  a carriage return (e.g. "00000010\n" if only switch #2 is pressed)

- A binary version was also designed that favour transmission efficiency. A single character is transmitted to
  arduino to control simultaneously the 8 lamps (1 bit per lamp). Symetrically, a single character (1 bit per
  switch) is transmitted by the arduino each time a switch is pressed or released. With this version, the
  switches scanning is so fast that a burst of char's can be observed at each switch closure or opening. Some
  debouncing is required either at PC SW level (alternatively it may be done at arduino sketch level).