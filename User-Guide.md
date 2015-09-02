###About The Board

###LEDs

The RED led is attached to GPIO2 which is also the TX pin of UART1. When downloading firmware, the UART1 dumps the data transmitting on UART0 by instinct. So the RED led will blink while downloading firmware.

By default, the firmware uses UART1 as the debug messaging console, so the RED led will also blink when there's something printed out of UART1.

The BLUE led is the indicator led. It has the following blink patterns:

* breathing - Under configuration mode
* blink twice quickly then off 1s - requesting IP address from router
* blink once quickly then off 1s - connecting to the server
* on 1s then off 1s - The node is online
* on constantly - the node is dead for not getting IP or not connecting to server.
* blink quickly (on 100ms then off 100ms) - OTA 




###Process of Connecting to Cloud

Assuming that user has finished the configure operation and Pion One can join WiFi router now, the following are steps Pion One will take to connect to the Could:

![](http://www.seeedstudio.com/wiki/images/f/f8/Pion_one_connecting_cloud.png)

###Debug Console

The GPIO2 is the TX of UART1 (UART1 only has TX). So if you want to view the debug messages, connect the GPIO2 to a UART RX port, then configure the baud rate to 74880.

###Repair Bricked Pion One

Follow the steps below:

1. Download files:
    1. Flash tool: 
    2. Firmware: 
    3. Bootloader binary and other binaries: http://www.seeedstudio.com/wiki/images/f/f1/Esp8266_sdk1.1.1_bins.zip

###Use Pion One Offline

#### Use Pion One as Arduino

#### Use Pion One's SDK and Program in Arduino-Style



