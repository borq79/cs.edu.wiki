## Introduction
This shows you how to wire up the weather station on a Breadboard so that you can test the parts and software integration before soldering it to the PCB. This is similar to the wire up as the [[4-pin BME280 and power from the USB Cable|DIY-Weather-Station-Session-2-Wire-Up-4-Pin]] but the power source is via a 9V Battery.

**Note** Power is supplied via the 9V battery. Don't have the 9V battery hooked up while programming NodeMCU.

[[See Session 2|DIY-Weather-Station-Session-2]]) for the parts list.

## Wire Up
### With 4-pin BME280 and power from 9V Battery
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/diy_weather_station/weatherwireup_4pinbme_battery.png]]

### Steps
1. Place the NodeMCU with the Vin pin placed in Breadboard slot I:1. That should place the 3V3 in B:1 and A0 at I:15
1. Place the 4-pin BME280 so that VIN is in F:25, and SDA is in F:22
1. Place the 51K resistor across the bridge so that a leg is in G:28 and E:28
1. Place the Photoresistor across the bridge so that a leg in in F:30 and E:30
1. Run a red wire from J:5 (3v3 pin) to G:25 to power the BME280
1. Run a green wire from J:6 (GND pin) to G:24 to ground the BME280
1. Run a purple wire from A:14 (D1 pin) to G:23 for the i2c SCL line on the BME280
1. Run a yellow wire from A:13 (D2 pin) to G:22 for the i2c SDA line on the BME280
1. Run a green wire from A:9 (GND pin) to A:30 for the ground in the voltage divider
1. Run a red wire from A:10 (3v3 pin) to A:28 for the 3.3V supply to the voltage divider
1. Run a red wire from H:30 to H:28 to complete the series voltage divider
1. Run a blue wire from J:30 to J:15 for the voltage divider measurement
1. Run the 9V Battery to the + and - rails on the Breadboard
1. Run the + rail to J:1 (Vin pin) to power the NodeMCU
1. Run the - rail to J:2 (Gnd pin) to ground the NodeMCU

**Note** Power is supplied via the 9V battery. Don't have the 9V battery hooked up while programming NodeMCU.
