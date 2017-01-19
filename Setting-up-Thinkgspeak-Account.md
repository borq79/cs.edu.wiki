# How to Setup a Thingspeak (Mathworks) Account for the DIY Weather Station

This page shows you how to setup the ThingSpeak account for the Cary Area Public Library DIY Weather Station project. The ThingSpeak site will be used to host the graphs for our weather station. Once your weather station is powered on it will report the data (temperature, humidity, light intensity, and barometric pressure) to the ThingSpeak site via HTTP. Note that the data will be sent in an insecure manner, but will not contain any sensitive data other than your ThingSpeak API key and channel ID. Keep this in mind if you ever decide to change what is sent to the site. You may need to update the code to use HTTPS instead.

ThinkSpeak doesn't charge anything for the [[free tier|https://thingspeak.com/prices]]. At the time of creating this their free tier allows:
* Free for small non-commercial projects and for evaluation of the service
* 3 million messages/year (~8,200/day - Based on constant update rate)
* Message update interval limit - Every 15 seconds
* Compute Timeout is 20 seconds

Based on our application, a single device should send approx. 525,600 messages/year.

1. Go to the [[ThingSpeak|https://thingspeak.com/]] site
1. Click 'Sign Up' in the upper right corner
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/thingspeak/thingspeak_signup.png]]
1. Click 'Create Account' in the bottom left of the window
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/thingspeak/thingspeak_mathworks_create.png]]
1. Create a Mathworks account - Note, you will have to verify your email
1. Login into the ThingSpeak site using your new Mathworks account
1. Go to Channels -> My Channels
1. Click on 'New Channel'
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/thingspeak/thingspeak_new_channel.png]]
    1. Enter the name 'diyweather'
    1. Enter the description - your choice
    1. Enter the four fields, temp, humidity, pressure, and brightness
    [[https://github.com/borq79/cs.edu/blob/master/wiki/images/thingspeak/thingspeak_configure_channel.png]]
1. Click 'Save Channel' at the bottom of the page
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/thingspeak/thingspeak_save_channel.png]]
1. Verify that there are four graph panels, one for each field
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/thingspeak/thingspeak_channel_stats.png]]
1. Go to the 'API Keys' tab and verify that there is a Write and Read API Key. These will be needed in the second Session when we test our weather station
[[https://github.com/borq79/cs.edu/blob/master/wiki/images/thingspeak/thingspeak_api_keys.png]]
