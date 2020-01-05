# Plant Emoji

## Parts List
* [Soil Hygrometer Humidity Detection Module Moisture Water Sensor](https://www.amazon.com/gp/product/B01FDGUHBM/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* [Atomic Market MAX7219 Dot Matrix Module Microcontroller](https://www.amazon.com/MAX7219-Microcontroller-Compatible-Atomic-Market/dp/B00TNNDH0A/ref=sr_1_2?ie=UTF8&qid=1493170690&sr=8-2&keywords=max7219)
* [Optional Expansion Board](https://www.amazon.com/Phantom-YoYo-ProtoShield-prototype-expansion/dp/B00L62RY96/ref=sr_1_1?s=electronics&ie=UTF8&qid=1491432447&sr=1-1&keywords=arduino+expansion+board)
* [Arduino Uno Starter Kit](https://www.amazon.com/ELEGOO-Starter-Tutorial-Compatible-Official/dp/B01DGD2GAO/ref=sr_1_9?keywords=arduino+uno+kit&qid=1575943244&sr=8-9)
* [[1 Piezo Speaker | https://www.adafruit.com/product/160?gclid=CjwKEAjwq5LHBRCN0YLf9-GyywYSJAAhOw6mNTLudzQIozt9MEIaFC9oX3PyGt5Nx4d0WupYk-9wWxoCBp3w_wcB]]



## Instructions
There are two sets of instructions for this project. It is a good idea to first mock up the project to ensure everything works before moving on to the [final assembly](#final-assembly) that involves soldering parts together.

### Mock up the project

#### Programming the Arudino Uno
1. Download the [[code here|https://github.com/borq79/cs.edu/blob/master/projects/arduino/plant_emoji/src/plant_emoji/plant_emoji.ino]]
1. Open the Arduino IDE
1. Compile the Source
1. Send the Program to the Arduino. Instructions [here](https://www.arduino.cc/en/Guide/Environment#toc9) on how to do this.

#### Wire mockup
1. Run a red male-male wire from the 5V pin on the Arduino into the red positive row of the breadboard located beside row j.

2. Run a green male-male wire from the GND pin on the Arduino to the blue negative row on the breadboard located beside the red positive row.

3. Locate the soil sensor and the soil sensor board

4. Connect the two parts using female-female wires. Note that the sensor board has a + and - on the pins. See the image below for an example. Note the color of the wires and the orientation of the parts. The + leads to the gray wire, and the - leads to the purple wire. In later steps these pins are going to be soldered together rather than using the two female-female wires.
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/soil_sensor_configuration.jpg">

5. Wire up the sensor board according to the schematic. **NOTE** Your part may have 4 pins. The D0 is not used. Just use Vcc, GND, and A0. The schematic diagram is wiring up A0 using the grey wire.

6. Wire up the display matrix according to the schematic. **NOTE** The pins may be in a different order on the part then what is described here or what is in the diagram. The diagram, for example, has the CS and CLK lines in a different order.

7. Place the Piezo so that one leg goes into the GND (blue) row of the breadboard and the other leg is connected via a female-male wire that goes to pin 6 of the Arduino.

You should now be able to power up the board either using the USB cable plugged into the PC or using a 9V battery and adapter.
**NOTE** Don't plug the USB and the 9V battery in at the same time.

To test your setup, grab a moist paper towel and place it across the two legs of the soil sensor. When the towel is on the sensor the face on the display should be happy. When it is removed it should be sad. It will be sad when the board first powers on.

### Final Assembly
These steps are used to create a setup that will sit in the potted plant. It can be tricky, and there is no 'right' way. The goal is to keep the part as compact as possible and to keep the wires short and out of the way. It is recommended that you leave your mock up together as a reference and move only one part at a time to the expansion board.

1. The expansion board has two sides. The side with the pin headers (black rectangles with holes in them) is the top. The Arduino will go under the board so that the pins from the underside of the expansion board will to into the Arduino's headers. Make sure the pin names line up (for example the A0 pin on the expansion board fits into the A0 pin of the Arduino). They should all line up evenly. Don't push the board all the way in yet, this is just to test that things fit.
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/shield_view1.jpg">
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/shield_view2.jpg">

2. Put the Arduino over the side for the next few steps

3. Cut several ~2" wires that match the colors in the schematic and strip both ends of each wire

4. Solder the wires to the corresponding pins on both the matrix
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/display_wires.jpg">

5. Solder the soil sensor and the soil sensor board together and attach the wires to the sensor board
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/soil_sensor_wires.jpg">

6. Pick up one of the blue wires and loop one end of the wire and place it over the respective pin of the expansion board where the Arduino pin A0 will sit. For example, in this image the A0 pin is being wired up. Note that the non-hooked end will go into one of the pads on the expansion board that has 3 pins connected. Solder the hooked end to the pin on the expansion board. Solder the other end into the expansion board with the 3-wide pin. **NOTE** When soldering the side with the hook, make sure it is as close to the board as possible so the Arduino can fit on top of the pin when assembly is finished
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/wire_hooks.jpg">

7. The parts should start to look like this before proceeding to the next step
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/parts_layout.jpg">

8. Repeat the above step for remaining 4 wires that go into the Arduino. Hook each end, solder to the respective pin and then run to a pin with 3 connected. Their colors will be yellow (2x), blue, and white. Blue goes to pin 2, yellow to pin 3 and another to pin 6. The white goes to pin 4.

9. Turn the part over and secure any remaining wires and trim them.
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/finish_bottom.jpg">

10. Run the Vcc and GND wires from the parts to the vertical running 5V and GND lines on the expansion board

11. Solder them in place

12. Run the wires to their respective 3-wide holes with the corresponding color (on the underside) and pin.

13. Solder them in place
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/finish_top.jpg">

14. Plug the Arduino into the expansion board

<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/final_wire_up.jpg">

15. Test the board using a 9V battery and the wet paper towel

16. Secure the matrix and soil sensor to the part using hot glue

17. Secure a 9V battery to the back of the Arduino with hot glue

## Schematic
<img src="https://raw.githubusercontent.com/borq79/cs.edu/master/projects/arduino/plant_emoji/images/plant_schematic.png" width=1600>

## Code
[[Arduino Source|https://github.com/borq79/cs.edu/blob/master/projects/arduino/plant_emoji/src/plant_emoji/plant_emoji.ino]]
