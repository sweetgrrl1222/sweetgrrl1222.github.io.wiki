# Overview
I created a pair of sound responsive GEMMA earrings using two tutorials, [https://learn.adafruit.com/gemma-hoop-earrings/overview](https://learn.adafruit.com/gemma-hoop-earrings/overview) and [http://www.slickstreamer.info/2014/08/neopixel-vu-earrings-wearable-arduino.html?m=1](http://www.slickstreamer.info/2014/08/neopixel-vu-earrings-wearable-arduino.html?m=1).

# Requirements
* [GEMMA](https://www.adafruit.com/products/1222), set of two
* [NeoPixel ring](https://www.adafruit.com/products/1463), set of two
* [Lithium Ion Polymer Battery with charger](https://www.adafruit.com/products/1317), set of two
* [Sparkfun #9868](https://www.sparkfun.com/products/9868), set of two
* Earring hangers
* Stranded wire
* Double stick tape
* Soldering iron
* Solder
* Scissors
* Something to strip wire with (or use scissors)

# Circuit Diagrams
* [Diagram 1](https://cdn-learn.adafruit.com/assets/assets/000/011/041/original/flora_gemma-hoop-earrings-diagram.jpg?1379518654)
* [Diagram 2](http://4.bp.blogspot.com/-IYqWpgexXFM/U-iPB6u4ffI/AAAAAAAAOK8/nT4iGcQL61Y/s1600/earring_mic.png)

# Code
* [Code for programming the earrings](https://gist.githubusercontent.com/evilmachina/66e160d78c728afb335f/raw/70396f9e1724b337336ea15adb3f8b422d0b4b41/VU_earrings.ino)

# Steps
* Cut and strip wires in order to connect the GEMME to the NeoPixel Ring.
* Solder stranded wires in three spots on the NeoPixel Ring, following Circuit Diagram 1
  * D1 to Data Input
  * GND to GND
  * Vout to Power
* Arrange Gemma in center of the ring
* Connect the mic on the front side, following Circuit Diagram 2
  * A1 to AUD
  * Gnd to GND
  * 3Vo to VCC
* Make sure that you use the 3.3v out and not VOut
* Follow the directions [here](https://learn.adafruit.com/gemma-hoop-earrings/program-over-usb), to set up the program.
* Program over usb using code listed above
* Attach jewelry findings
* Use double-sided tape and attach battery to the back of the earrings
* Wear earrings and enjoy