# How to Setup a Blynk Account for the DIY Weather Station

This page shows you how to setup the [[Blynk|http://docs.blynk.cc/]] account for the Cary Area Public Library DIY Weather Station project. The Blynk application (Android or iOS) application is a real-time display of the graphs for our weather station. Once your weather station is powered on it will report the data (temperature, humidity, light intensity, and barometric pressure) to the Blynk site which will then relay it to your application on your phone/tablet. The Blynk application is very similar to the ThinkSpeak application, it is just another way to do it. The idea is to give you several options to present your sensor data.



[[https://github.com/borq79/cs.edu/blob/master/wiki/images/diy_weather_station/blynk_app_screenshot.png]]


1. Go to the [[Blynk Site|http://www.blynk.cc/getting-started]]
1. Download the application for either Android or iOS
1. Open the application and click on 'Create New Project'
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/blynk/blynk_create_project.png]]
1. Name the application 'DIY Weather' and select ESP8266 as the 'Hardware Model'
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/blynk/blynk_name_project.png]]
1. Click on the '+' to add a new widget
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/blynk/blynk_widget_box.png]]
1. Select the 'Gauge' widget
1. Name the widget 'Temp'
  1. Set the input to 'Virutal' pin 1
  1. Set the range from 0 to 100
  1. Select the color of your choice
  1. Set the Reading Frequency to '1 sec'
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/blynk/blynk_temp_gauge.png]]
1. Perform the above three more times
  * Humidity, Virtual pin 2
  * Pressure, Virtual pin 3
  * Light, Virtual pin 4
1. Add a new widget of type 'Graph' and hook it up to Virtual pin 5. Select Line or Bar (your choice)
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/blynk/blynk_light_graph.png]]
1. Verify the dashboard looks as follows:
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/blynk/blynk_app_landing.png]]
