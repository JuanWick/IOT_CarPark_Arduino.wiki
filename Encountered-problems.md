At the beginning of the project, we were prototyping with the **Arduino Genuino/Uno** board, but the communication between the **ESP8266 WeMos** Wifi module and the Arduino board was a blocking point.

So we just moved on with developing all the code on the WeMos module and we linked the components to it.

Another problem was encountered when we wanted to use the **Grove LCD RGB Backlight** display. We did know that the Grove screen was to link on the same pins that the **accelerometer** and we didn't know well how to use the breadboard.

Before the setup of ThingsBoard and Blynk and sending data via a POST request, we were tying to send data to the dashboard within a ping payload override with our data hidden in the end of the message data. The problem was in the fact that many WiFi networks (open or not) are blocking the ping to servers. So we chose to go through a POST request, but an upgrade could be made with this functionality to make the module a better one.