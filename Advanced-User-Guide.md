###About The Board

###LED Blink Patterns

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
    1. Flash tool: http://bbs.espressif.com/download/file.php?id=385
    2. Firmware: [user1.bin](https://github.com/Seeed-Studio/Pion_One/blob/master/users_build/local_user/user1.bin) [user2.bin](https://github.com/Seeed-Studio/Pion_One/blob/master/users_build/local_user/user2.bin)
    3. Bootloader binary and other binaries: http://www.seeedstudio.com/wiki/images/f/f1/Esp8266_sdk1.1.1_bins.zip
2. Unzip .rar and .zip files
3. Install the driver for CP2102 ( Windows 7+ may install automatically) 
4. Open ESP FLASH DOWNLOAD TOOL V1.2
5. Configure like picture below
6. Click START
7. Press FUNCTION key then press RESET key
8. The download should begin, if not, please redo step 7.

![](http://www.seeedstudio.com/wiki/images/7/7d/Esp_flash_download_tool_cinfig.png)

After this, you may add this node as a new one to your account with the mobile App.


###Use Pion One Offline

#### Use Pion One as Arduino

#### Use Pion One's SDK and Program in Arduino-Style



