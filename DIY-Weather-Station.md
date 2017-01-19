# DIY Weather Station

The DIY Weather Station is a standard introductory project, but it provides a good overview of the basic concepts needed to move on to more difficult projects. This version of the weather station uses the NodeMCU rather than the Arduino. The NodeMCU allows us to use the ESP8266 while avoiding more complicated topics like level shifters, Zener Diodes, voltage regulators, etc. (the Arduino operates on 5V and the ESP8266 operates on 3.3V).

## The Weather Station
* Runs on 9V
* Wall or battery powered
* Light, temp, humidity, and pressure
* Wifi enabled
* Sends data to thingspeak
* Hosts web server for configuration

### The Weather Station
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/diy_weather_station/weatherstationfar.jpg]]
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/diy_weather_station/weatherstationclose.jpg]]

### Integration with Blynk.cc and ThingSpeak
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/diy_weather_station/blynk_app_screenshot.png]]

## Goals of Sessions
* Learn how to program the NodeMCU
* Learn how to monitor temperature, humidity, pressure, and light intensity
* Learn how to create and read a schematic
* Learn how to wire up (solder) components on a PCB
* Learn how to integrate components and sensors into a single application
* Build a functional weather station that can be monitored from the internet

## Course Plan - Subject to Change
*	[[Session 1|DIY-Weather-Station-Session-1]]– January 5th
    *	Introduction
    *	Safety Overview
    *	How to Solder
    *	Solder up BME/BMP280
*	[[Session 2|DIY-Weather-Station-Session-2]] – January 19th
    *	Schematics
    *	Breadboard wire up Test
    *	Configure NodeMCU modules
    *	Thingspeak accounts
    * Blynk.cc account / setup
*	Session 3 – February 2nd
    *	How to solder review
    * Solder headers
    * Wire up PCB
*	Session 4 – February 16th
    *	PCB Soldering
*	Session 5 – March 2nd
   *	Final assembly and test
   *	Review

## Hazards and Warnings
The following are some hazards you will encounter in the sessions:
* Drilling
* Sharp metal edges
* Metal Filings
* Electricity
* Solder
* Soldering Iron
* EYE PROTECTION REQUIRED

## Soldering
* Be very cautious
* 300&deg; F to 900&deg; F
* Melt and Fuse Metal
* Assume entire rod is hot!
* Assume it is always on!
* Unplug when done and let cool 20 – 25 minutes
