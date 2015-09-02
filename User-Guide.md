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




###Process of connecting to cloud

Assuming that user has finished the configure operation and Pion One can join WiFi router now, the following are steps Pion One will take to connect to the Could:

1) Power on, then try to join the WiFi router...

2.1) Joined the router and got IP address.

2.2) Can not get IP address after 1 minute, then die, should reset it manually to continue.

3) Try to connect the cloud...

4.1) Connected the cloud, try to hand-shake with server...

4.2) Can not connect to the cloud after 60 shots, then reboot, back to step 1)

5.1) Authentication is ok, hand-shake succeed, become online

5.2) Fail to authenticate, then die, should reset it manually to continue.

6) Keep alive, communicate with cloud server, check online per 60 seconds.

7) If heart beat lost, back to step 3)

###Debug Console

The GPIO2 is the TX of UART1 (UART1 only has TX). So if you want to view the debug messages, connect the GPIO2 to a UART RX port, then configure the baud rate to 74880.

###Download Firmware Manually