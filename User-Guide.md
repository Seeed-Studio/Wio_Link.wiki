###About The Board

###LEDs

The Blue led is attached to GPIO2 which is also the TX pin of UART1. When downloading firmware, the UART1 dumps the data transmitting on UART0 by instinct. So the blue led will blink while downloading firmware.

By default, the firmware uses UART1 as the debug messaging console, so the blue led will also blink when there's something printed out of UART1.

The red led is the indicator led. It has the following blink patterns:

* on 1s and off 1s - The node is online
* blink quickly - requesting IP address from router
* on constantly - the node is dead for not getting IP or not connecting to server.
* blink twice quickly then off 1s - in smart config state

###Debug Console

The GPIO2 is the TX of UART1 (UART1 only has TX). So if you want to view the debug messages, connect the GPIO2 to a UART RX port, then configure the baud rate to 74880.

###Download Firmware Manually