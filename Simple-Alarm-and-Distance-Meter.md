# Simple Alarm and Distance Meter
Borrowed From [[Here |https://www.makeuseof.com/tag/how-to-make-a-simple-arduino-alarm-system/]] and [[Here | https://twitter.com/arduino/status/935616325103349760]]

<img src="https://cdn.makeuseof.com/wp-content/uploads/2013/08/led-rgb-test.jpg" width=400>

This project allows you to start learning how to program the Arduino microcontroller. Upon completion of this project you should have some basic understanding of how to update the Arduino's programming and wire up a simple project. The Arduino kit used in this project allows you to easily transition to other projects on this page as several of them utilize the this kit.

## Parts List
* [[Arduino Kit and Breadboard | https://www.amazon.com/Smraza-Starter-Arduino-Breadboard-Acrylic/dp/B01LX65IK2/ref=sr_1_4?s=electronics&ie=UTF8&qid=1491432224&sr=1-4&keywords=arduino+breadboard+kit]]
* [[1 1000F Capacitor | https://www.sparkfun.com/products/8982?_ga=1.3780793.801033408.1491430810]]
* 1 10K Ohm resistor - Part of Arduino Kit
* [[1 Piezo Speaker | https://www.adafruit.com/product/160?gclid=CjwKEAjwq5LHBRCN0YLf9-GyywYSJAAhOw6mNTLudzQIozt9MEIaFC9oX3PyGt5Nx4d0WupYk-9wWxoCBp3w_wcB]]
* [[SainSmart HC-SR04 Ranging Detector Mod Distance Sensor (Blue)	|	https://www.amazon.com/dp/B004U8TOE6?tag=mak041-20]]
* [[10 LEDs from a WS2812B Individually Addressable LED Strip Light	$27.99 | https://www.amazon.com/gp/product/B00ZHB9M6A/ref=oh_aui_search_detailpage?ie=UTF8&psc=1]]
* [[ (Optional) Nokia Display | https://www.amazon.com/gp/product/B00O2LLT30/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1]]

## Steps
1. Program the Arduino by following the steps [below](#steps-to-program)
1. Solder the three wires to the LED strip
1. Wire up the entire project according to the [schematic below](#schematic)

### Tips for a successful project
* Some of the parts may not match 100% to the pins on the schematic. Review the pin names (e.g. Vin, GND) to be sure you have it wired up correctly before supplying power to the Arduinio
* Make sure the capacitor is oriented correctly. It has polarity and has to be in the right way in order to work (the gray paint should help you position the part correctly).
* The distance sensor requires you to have approximately 71cm (28" inches) of distance between the sensor and the edge of the door. To test this out in the lab, put up a stationary object (e.g. back of the laptop) and place the sensor about 71cm away from the object. Hold the sensor still. Then run your hand between the sensor and the stationary object to simulate someone walking through the door.


### Customizing your alarm
* If you wish to change how long the alarm sounds, change [this line](https://github.com/borq79/cs.edu/blob/master/projects/arduino/simple_alarm_system/src/alarm/alarm.ino#L20). The time is in milliseconds (1 second * 1000).
* Currently you CANNOT change the color of the text on the display as it is a monochromatic display and only shows text in yellow. You can change the text size, however, by editing [these lines](https://github.com/borq79/cs.edu/blob/master/projects/arduino/simple_alarm_system/src/alarm/alarm.ino#L45-L53)
* Change the distance (width) of the sensor for your size door [here](https://github.com/borq79/cs.edu/blob/master/projects/arduino/simple_alarm_system/src/alarm/alarm.ino#L25)
* [This method](https://github.com/borq79/cs.edu/blob/master/projects/arduino/simple_alarm_system/src/alarm/alarm.ino#L59) can be changed to only update the display and not sound an alarm but you may require assistance. The first two `if` statements should be commented out. Another option is to simply remove the speaker and/or lights from the board.
## Schematic
<img src="https://github.com/borq79/cs.edu/raw/master/projects/arduino/simple_alarm_system/alarm_schematic.png">

## Code
[[Arduino Source|https://github.com/borq79/cs.edu/blob/master/projects/arduino/simple_alarm_system/src/alarm/alarm.ino]]

## Steps to Program
1. Download the [[source code zip file here|https://github.com/borq79/cs.edu/archive/master.zip]]. *Note* As the zip file is quite large, you could also skip the download of the zip file (and the next step) and download the files individually. To do so create a directory (on the Desktop is fine) called 'alarm' and download all .cpp, .h, .c, and .ino files and then open the project by double clicking on the alarm.ino file. 
1. Extract the zip file (on the Desktop is fine) and go to the folder projects/arduino/simple_alarm_system/src/alarm/ and double click on the alarm.ino file to open the project. 
1. Download the Library that controls the Distance Sensor [[Here|https://github.com/borq79/cs.edu/raw/master/projects/arduino/simple_alarm_system/src/alarm/lib/NewPing_v1.8.zip]]
1. Download the Library that controls the Piezo [[Here|https://github.com/borq79/cs.edu/raw/master/projects/arduino/simple_alarm_system/src/alarm/lib/NewTone_v1.0.zip]]
1. Import the two libraries into the Arduino IDE
    1. Go to Sketch -> Include Library -> Add .ZIP Library... <br/><img src="https://github.com/borq79/cs.edu/raw/master/wiki/images/misc/add_zip_library.png">
    1. Select the zip file you downloaded in step 2
    1. Repeat this step for the library downloaded in step 3
1. Import the Adafruit NeoPixel Library into the Arduino IDE
    1. Go to Sketch -> Include Library -> Manage Libraries... <br/><img src="https://github.com/borq79/cs.edu/raw/master/wiki/images/misc/add_standard_library.png">
    1. Search for 'Adafruit Neopixel'
    1. Select the 'Adafruit Neopixel' cell and then click install
    <img src="https://github.com/borq79/cs.edu/raw/master/wiki/images/misc/add_standard_library_second_step.png">
1. Compile the Source
1. Send the Program to the Arduino. Instructions [here](https://www.arduino.cc/en/Guide/Environment#toc9) on how to do this.
