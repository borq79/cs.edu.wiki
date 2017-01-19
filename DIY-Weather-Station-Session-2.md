## Introduction
In this session we will focus on :
* Reading a Schematic
* Wiring up the entire project on a Breadboard
* Updating the NodeMCU Firmware
* Installing the DIY Weather Station application
* Configuring the Weather Station to work on the Library Wifi
* Hooking the Weather Station up to ThingSpeak
* Hooking the Weather Station up to Blynk.cc

## Materials
* [[Session Two PowerPoint Presentation|https://github.com/borq79/cs.edu/blob/master/projects/nodemcu/diy_weather/materials/PresentationSessionTwo.pptx]]

## Parts List ([[See Session 1 for Order Info - Introduction|DIY-Weather-Station-Session-1]])
* 1 Photo Resistor
* 1 51k Resistor
* Breadboard
* 1 BME280
* 1 NodeMCU
* NodeMCU compatible USB cable
* 8 Male-Male wires
* Optional 9V Battery and 9V clip

## Wire Up
* [[With 4-pin BME280 and power from the USB Cable|DIY-Weather-Station-Session-2-Wire-Up-4-Pin]]
* [[With 4-pin BME280 and power from 9V Battery|DIY-Weather-Station-Session-2-Wire-Up-4-Pin-Battery]]
* [[With 6-pin BME280 variant and power from the USB Cable|DIY-Weather-Station-Session-2-Wire-Up-6-Pin]]

## Prepare the IDE For Building the Weather Station
The Weather Station depends on a few libraries in order to run. Some of the libraries can be installed directly from the Library Manager, others must be installed as a zip.

### SparkFunBME280
The SparkFunBME280 library is part of the Arduino libraries included with the IDE so it can downloaded it via the Library Manager.

1. Go to *Tools->Boards->Boards Manager *and search for *SparkFun BME280*. The *SparkFun BME280 by Marshall Taylor* should come up. Install the latest version.
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/nodemcu/arduino_sparkfun_lib_install.png]]

### ThingSpeak
he ThingSpeak library is part of the Arduino libraries included with the IDE so it can downloaded it via the Library Manager.

1. Go to *Tools->Boards->Boards Manager *and search for *ThingSpeak*. The *ThingSpeak by Mathworks* should come up. Install the latest version.
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/nodemcu/arduino_thingspeak_lib_install.png]]

### SimpleTimer
The SimpleTimer library is not included with the Arduino IDE so it has to be downloaded and installed manually.

1. Download the [[SimpleTimer Zip|https://github.com/schinken/SimpleTimer/archive/master.zip]].
1. Go to **Sketch->Include Library->Add .ZIP Library** and choose the SimpleTimer-master.zip that was downloaded
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/nodemcu/add_zip_library.png]]

### Blynk
The Blynk library is not included with the Arduino IDE so it has to be downloaded and installed manually.

1. Download the [[Blynk v0.4.4 Zip|https://github.com/blynkkk/blynk-library/archive/v0.4.4.zip]].
1. Go to **Sketch->Include Library->Add .ZIP Library** and choose the blynk-library-0.4.4.zip that was downloaded
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/nodemcu/add_zip_library.png]]


## Building and Flashing the Weather Station
1. Ensure the Arduino IDE is setup according to the section [[Using the Arduino Framework and IDE|NodeMCU-Arduino-Framework-Arduino-IDE]]
1. Ensure the libraries are installed according the directions in the previous section
1. Download the Weather Station zip or clone the git repo: [[https://github.com/borq79/cs.edu|https://github.com/borq79/cs.edu]]
1. Open projects/nodemcu/diy_weather/source/weather/weather.ino
1. Verify the sketch by clicking on the check icon in the upper left of the Arduino IDE

### Create and upload the weather.ini file
1. Create a folder named 'data' in the projects/nodemcu/diy_weather/source/weather/ directory
1. Create a file called weather.ini in the newly created projects/nodemcu/diy_weather/source/weather/data directory
1. Open the weather.ini file in an editor and add the following lines, setting the respective values. Leave the Wifi password blank if there isn't one (e.g. open wifi)
  ```ini
  ssid:SSID_FOR_YOUR_WIFI
  wifipassword:YOUR_WIFI_PASSWORD
  thingspeakapikey:YOUR_THINGSPEAK_API_KEY
  thingspeakchannelid:YOUR_THINGSPEAK_CHANNEL_ID
  blynkapikey:YOUR_BLYNK_API_KEY
  ```
1. Go to **Tools->ESP8266 Sketch Data Upload**
The file should be written to the NodeMCU in /weather.ini

### Upload the build
1. After you upload the weather.ini file, click on the left-facing arrow in the upper left of the Arduino IDE (to the right of the verify check box icon). Make sure it is plugged in via the USB port and the correct port in **Tools->Port** is selected
1. Go to **Tools->Serial Monitor** and verify that the sensors are being read correctly.
