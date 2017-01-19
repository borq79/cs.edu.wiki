# How to Program the NodeMCU Using the Arduino Framework and IDE
Many makers are already familiar with the Arduino language (based on C/C++) and the [[Arduino IDE|https://www.arduino.cc/en/main/software]]. The NodeMCU comes pre-flashed with the [[Lua Programming Language|Lua-Programming-Language]] Interpreter and there are many images based on the Lua Interpreter. But what if you won't want to use Lua or you are writing an application that needs more memory than is available when the Lua Interpreter is loaded. Whatever the case may be, the Arduino/NodeMCU community has you covered. This section discusses how to use the Arduino Framework and IDE to program your NodeMCU.

In the [[NodeMCU Overview|NodeMCU-Overview]], we learned that the NodeMCU is based on the [[ESP8266|https://en.wikipedia.org/wiki/ESP8266]], so when interacting with libraries or tools you may see the two used interchangeably.

## Setting up the Arduino IDE
*Images courtesy of [[SparkFun|https://learn.sparkfun.com/tutorials/esp8266-thing-hookup-guide/installing-the-esp8266-arduino-addon]]*

1. Open the Arduino IDE (version 1.6.4 or higher)
1. Go to **File -> Preferences** and in the *Additional Board Manager URLs* enter the following URL:
  ```
  http://arduino.esp8266.com/stable/package_esp8266com_index.json
  ```
[[https://cdn.sparkfun.com/assets/learn_tutorials/3/6/5/arduino-board-manager-link.png]]
1. Go to *Tools->Boards->Boards Manager *and search for *ESP8266*. The *ESP8266 by the ESP8266 Community* should come up. Install the latest version.
[[https://cdn.sparkfun.com/assets/learn_tutorials/3/6/5/arduino-board-install.png]]
1. Now that the board is installed, go to *Tools->Boards* and select *NodeMCU 1.0 (ESP-12E Module)*
1. Ensure that the settings for the port, etc. are as depicted in this image:
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/nodemcu/arduino_ide_board_settings.png]]
1. Now create a sketch called HelloWorld and paste the following:

  ```arduino
  #include <Arduino.h>
  #include <SoftwareSerial.h>

  void setup() {
    Serial.begin(115200);
    Serial.println("Starting ...");
  }

  void loop() {
    Serial.println("Hello World");
    delay(2000);
  }
  ```
1. Verify and Upload the code to the NodeMCU (make sure it is plugged in via the USB port and the correct port in **Tools->Port** is selected)
1. Go to **Tools->Serial Monitor** and verify that the 'Hello World' phrase is printed every 2 seconds.
1. Download the [[ESP8266 File System Upload Tool|https://github.com/esp8266/arduino-esp8266fs-plugin/releases/download/0.2.0/ESP8266FS-0.2.0.zip.]] (Source: https://github.com/esp8266/Arduino/blob/master/doc/filesystem.md)
1. Go to the Arduino installation directory and create (if it doesn't already exist) a directory named 'tools'
1. Unzip the ESP8266 zip from step 1 and copy it to the tools directory so that it looks like this:
  ```
  [Arduino install Dir]/tools/ESP8266FS/tool/esp8266fs.jar
  ```
1. Restart the Arduino IDE
1. Verify that **Tools->ESP8266 Sketch Data Upload** exists
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/nodemcu/esp8266_fs_tools_menu.png]]
