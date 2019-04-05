COMPONENTS AND SUPPLIES

ESP8266 micro controller
Raspberry Pi (used for 2 5V pins)
2 light sensors
2 lasers
1 breadboard
2 RGB LEDs
3 blue LEDs
300 ohm resistors
150 ohm resistors
Jumper wires
Building material (lego, cardboard)

APPS AND ONLINE SERVICES

Arduino IDE
IBM Watson IoT platform

ABOUT THIS PROJECT

Introduction

Nobody likes to look for a parking space. With the help of an ESP8266 micro controller and some sensors we will make an end to this problem. 

Working Theory

Lasers will point to a light sensor.
This indicates that a parking spot is empty and makes an RGB LED go green.
When we put a car in-between the laser and light sensor the sensor won’t receive any light.
This indicates that a parking spot is taken and makes an RGB LED go red.
We will also use the blue LEDs to indicate where the car should go to find an empty spot.


Let's Build

We connect the lasers to the raspberry pi, we use this because the raspberry pi can output up to 5V.
The light receivers are connected to the ESP8266 because they only require 3.3V.
The data will be send to the ESP8266.

[[images/unknown.png]]

Connect the RGB LEDs to the ESP8266.
In order to connect them properly we will need to use some resistors, we use a 300Ω and a 150Ω one. Connect the R, G and B wires to the GPIO on the ESP8266 so we can give them the correct value later. 

[[images/unknown-1.png]]

Now we will connect the 3 blue LEDs, they will be used as indicator LEDs so the driver knows where he needs to go to find an empty parking spot.
This time we will only use a 300Ω resistor for each LED. We also connect each LED to the GPIO pins because we want to activate them using the ESP8266.

[[images/unknown-2.png]]