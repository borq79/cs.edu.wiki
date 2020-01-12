# Acrylic LED Sign

[[Inspired by this project|https://learn.adafruit.com/led-acrylic-sign]]


<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/purplepurdue.jpg?1503845726" width=400>


* [[YouTube Video of CNC Carving a Purdue P|https://youtu.be/_H4qnLh6H-I]]
* [[YouTube Video of CNC Carving a Pokemon Character|https://youtu.be/0XFh-swISEQ]]
* [[YouTube Video of Purdue P Lit|https://youtu.be/xa-YV78-Db0]]


This project allows you to build a small box that projects LEDs into an acrylic sheet. The sheet is etched by a CNC machine. You will need to create an account with the [Easel online](http://easel.inventables.com/users/sign_in) drawing platform. This is where you will make your design for the acrylic sheet.

## Parts List
* [[9V Power Supply|http://www.dx.com/p/arduino-9v-1a-power-adapter-black-2-flat-pin-plug-100cm-cable-126288#.WOV19zvytaR]]
* [[9V Battery Clip|https://www.amazon.com/AspenTek-Battery-Accessories-5-5mm-Arduino/dp/B00NIP0P9U/ref=sr_1_9?s=electronics&ie=UTF8&qid=1506381036&sr=1-9&keywords=9V+battery+clip]]
* 9V Battery
* [[Arduino Nano|https://www.amazon.com/gp/product/B00SGMEH7G/ref=oh_aui_search_detailpage?ie=UTF8&psc=1]]
* [[1 1000F Capacitor | https://www.sparkfun.com/products/8982?_ga=1.3780793.801033408.1491430810]]
* [[1 10K Ohm resistor|https://www.amazon.com/gp/product/B00IWXEUIU/ref=oh_aui_search_detailpage?ie=UTF8&psc=1]]
* [[Bumper Feet|https://www.adafruit.com/product/550]]
* [[Neopixel Strip|https://www.adafruit.com/product/1426]]
* [[Project Box|https://www.amazon.com/Hammond-1591GSBK-ABS-Project-Black/dp/B0002BENLY/ref=sr_1_9?ie=UTF8&qid=1506219090&sr=8-9&keywords=Project+Box+Black]]
* [[Mini Bread Board|https://www.amazon.com/Qunqi-Points-Breadboard-Arduino-ProtoShield/dp/B0132KFWAM/ref=sr_1_2?s=industrial&ie=UTF8&qid=1506218882&sr=1-2&keywords=mini+breadboard]]
* [[DC Jack|https://www.amazon.com/gp/product/B01ERPCV1Y/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1]]
* [[Diodes|https://www.adafruit.com/product/755]]
* [[Switches|https://www.amazon.com/gp/product/B01MXIVDCT/ref=oh_aui_search_detailpage?ie=UTF8&psc=1]]
* [[Poster Putty|https://www.amazon.com/Duck-Removable-Mounting-Poster-1436912/dp/B000BQMFEC/ref=sr_1_1?ie=UTF8&qid=1517923688&sr=8-1&keywords=poster+putty]]
* [[40x1 Pin Header|https://www.amazon.com/gp/product/B00FR19WQA/ref=oh_aui_search_detailpage?ie=UTF8&psc=1]]

## Instructions
### Programming the Arudino Nano
1. Download the [[code here|https://github.com/borq79/cs.edu/blob/master/projects/arduino/acrylic_sign/acrylic_sign.ino]]
1. Open the Arduino IDE
1. Import the Adafruit NeoPixel Library into the Arduino IDE
    1. Go to Sketch -> Include Library -> Manage Libraries... <br/><img src="https://github.com/borq79/cs.edu/raw/master/wiki/images/misc/add_standard_library.png">
    1. Search for 'Adafruit Neopixel'
    1. Select the 'Adafruit Neopixel' cell and then click install
    <img src="https://github.com/borq79/cs.edu/raw/master/wiki/images/misc/add_standard_library_second_step.png">
1. Compile the Source
1. Send the Program to the Arduino. Instructions [here](https://www.arduino.cc/en/Guide/Environment#toc9) on how to do this.

### Acrylic Design
1. Create an account on [Easel online](http://easel.inventables.com/users/sign_in)
1. Setup your project for a 8"x12"x1/4" sheet of Acrylic
1. You can import an SVG or PNG of something you want to trace.
1. Ensure the image only uses the top half of the acrylic, as we split the sheet into two halves.
1. Leave at least 1-1.5" of space on the bottom of the drawing for the slotted cut out that will be done after.

### Box Assembly
1. Cut a 1/4" x 1-15/16" rectangle out of the box top. It should be directly in the center of the lid
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/top.jpg" width=400>
2. On one side of the box (which will end up being the back) drill a 1/4" hole whose center is 1-3/4" over from the side of the box, and 3/16" up from the bottom of the box. This will serve as the hole for the DC jack/plug.
3. On the same side of the box (the back) cut a 1/4" x 1/8" rectangle (for the switch) that is flush with the bottom of the box and 1/2" from the side of the box (about half way between the DC jack and side of the box).
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/side.jpg" width=400>

4. Place the two bread boards inside the box, opposite the switch and DC jack cutouts. Make sure the tabs on the boards face inwards so that the boards are flush against the side of the box.
5. Solder two wires to the switch as in the diagram and glue the switch to the bottom of the box so that it aligns with the cutout and can be used from the outside when the lid is closed. Pin any two adjacent pins (e.g. the left and middle or right and middle) as they will be connected when the switch is closed. If you wire up the switch to only use the outer two pins, the switch will never close. Note, you will have one unused pin on the switch, which is expected.
6. Solder three wires to the DC Jack as in the diagram and glue the jack to the bottom of the box so that it aligns with the cutout and can be used from the outside when the lid is closed. In the diagram, the red wire connects to the pin farthest from the insert (hole in front where the plug goes). The middle pin is where the yellow wire goes. The green goes closest to the insert.
7. Solder a 4-pin header to the 8 LED strip on the input side (cut off 4 pins from the 40x1 header)
8. Under the LED strip, solder the two ground pins together using a very small wire
9. Place three female-male wires on the 8 LED strip (GND, VCC, and DIN) as in the diagram
10. Put some putty (poster putty) on the bottom center of the box and adhere the LED strip to the putty
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/ledstrip.jpg" width=400>

11. Wire up the rest of the parts as indicated in the wire diagram. Be sure to orient the parts accordingly. Note the orientation of the capacitor and the diodes.
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/topview.jpg" width=400>
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/topview2.jpg" width=400>
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/partscloseup.jpg" width=400>

12. Test out the wiring with a 9V battery, then with a 9V power supply, and then with the 9V battery and power supply. It should work in all three cases and the switch should always turn on and off the power regardless of the source. This allows you to move around with the 9V (no wires) or plug it in for longer periods of time.

### Troubleshooting Tips
* Ensure the diodes are facing the correct direction
* Ensure the capacitor is in the correct orientation (gray paint helps you identify the correct position)
* Ensure the three wires from the DC jack are correct. In the wire diagram of the entire setup below, the red wire goes to pin #1, the green goes to pin #2 (the common wire), and yellow goes to pin #3. Pin #1 is the shorter pin opposite to pin #3 (which is the longest). Pin #2 is the one on the side that does not have a pin opposite it. Pin #2 is the common/ground pin. Pin #1 is used to drive the wall power from the 9V power supply. Pin #3 is for the battery's power, and connects to the negative terminal of the battery. Pins #2 and #3 ohm out when not plugged in (meaning they short together). If you measure the voltage with GND on pin #2, and Vcc on pin #1 it should read 0V. If you plug in a power supply (or a 9v Battery with a DC plug adapter) it should read 9V. 

[[Source|https://www.amazon.com/gp/product/B01ERPCV1Y/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1]]
* Seek out help if the unit powers on with just the 9V battery or just the wall power, but not both

## Schematic
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/acrylic_sign/materials/acrylicsign.png">

## Code
[[Arduino Source|https://github.com/borq79/cs.edu/blob/master/projects/arduino/acrylic_sign/acrylic_sign.ino]]

