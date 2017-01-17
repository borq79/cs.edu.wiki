## Introduction
This shows you how to wire up the weather station on a Breadboard so that you can test the parts and software integration before soldering it to the PCB.

[[See Session 2|DIY-Weather-Station-Session-2]]) for the parts list.

## Wire Up
### Diagram of 6-pin BME280 and power from the USB Cable
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/diy_weather_station/weatherwireup_6pinbme_nobattery.png]]

### Steps
1. Place the NodeMCU with the Vin pin placed in Breadboard slot I:1. That should place the 3V3 in B:1 and A0 at I:15
1. Place the 6-pin BME280 so that Vcc is in F:21, and SDA is in F:24
1. Place the 51K resistor across the bridge so that a leg is in G:28 and E:28
1. Place the Photoresistor across the bridge so that a leg in in F:30 and E:30
1. Run a red wire from J:5 (3v3 pin) to J:21 to power the BME280
1. Run a green wire from J:6 (GND pin) to J:22 to ground the BME280
1. Run a purple wire from A:14 (D1 pin) to J:23 for the i2c SCL line on the BME280
1. Run a yellow wire from A:13 (D2 pin) to J:24 for the i2c SDA line on the BME280
1. Run a green wire from A:9 (GND pin) to A:30 for the ground in the voltage divider
1. Run a red wire from A:10 (3v3 pin) to A:28 for the 3.3V supply to the voltage divider
1. Run a red wire from H:30 to H:28 to complete the series voltage divider
1. Run a blue wire from J:30 to J:15 for the voltage divider measurement

Power is supplied via the USB port on the NodeMCU.
