### 1. About The Board

Wio Link is designed to simplify your IoT development. It is an ESP8266 based Wi-Fi development board for you to create IoT applications with open-source, plug and play electronics, mobile APPs and RESTful APIs.
![](https://ksr-ugc.imgix.net/assets/004/976/751/7d273f1694c9c37b446ae820ea49c92a_original.jpg?v=1448431948&w=680&fit=max&auto=format&q=92&s=d0c984a9f958d807035d12c045619660)

* Input Voltage：Battery holder: 3.4~4.2V; MICRO USB: 5V 
* Output DC Current: VCC: 1000mA MAX 
* Operating Voltage : 3.3V 
* Charge Current: 500mA MAX 
* Flash Memory: 4MByte  
* Size:  55mm*48mm 
* Weight: 26g
* CE/FCC/IC Certified


### 2. Status LEDs

The BLUE led is the network status indicating led. It has the following blink patterns:

* breathing - Under configuration mode
* blink twice quickly then off 1s - requesting IP address from router
* blink once quickly then off 1s - connecting to the server
* on 1s then off 1s - The node is online
* on constantly - the node is dead for not getting IP or not connecting to server.
* blink quickly (on 100ms then off 100ms) - OTA 

Note: The BLUE led is attached to GPIO2 which is also the TX pin of UART1. When downloading firmware, the UART1 dumps the data transmitting on UART0 by instinct. So the BLUE led will blink while downloading firmware.


The RED led is another status led which indicates the power status of Grove modules. All the six Grove interface's VCC converge together and can be controlled with GPIO 15. When the node is asked to go deep sleep mode, users can chose to configure if or not to power the Grove modules during sleep. The RED led will light on when Grove modules are powered and will go off when Grove modules aren't powered.


### 3. Process of Connecting to Server

Assuming that user has finished the configure operation and Wio Link can join WiFi router now, the following are steps Wio Link will take to connect to the server:

![](http://www.seeedstudio.com/wiki/images/7/7a/QQ20151027-0.png)

### 4. Debug Console

The GPIO2 is the TX of UART1 (UART1 only has TX). So if you want to view the debug messages, connect the GPIO2 to a UART RX port, then configure the baud rate to 74880.

The printed debug messages will be something like this:

```c
load 0x40100000, len 1396, room 16 
tail 4
chksum 0x89
load 0x3ffe8000, len 776, room 4 
tail 4
chksum 0xe8
load 0x3ffe8308, len 540, room 4 
tail 8
chksum 0xc0
csum 0xc0

2nd boot version : 1.4(b1)
  SPI Speed      : 40MHz
  SPI Mode       : QIO
  SPI Flash Size & Map: 32Mbit(1024KB+1024KB)
jump to run user1 @ 1000

Rüþ


Boot reason: 1
Node name: esp8266_node
Chip id: 0x0000a43e
Free heap size: 11944
Private key: 3fbb718166476e8d2e8b5b87bdfa785a
Node SN: c3c60c0cf3720fec7d599c0e41065232
start to establish network connection.
connect to ssid xxxxxxxx with passwd xxxxxxxx
Wait getting ip, state: CONNECTING
Wait getting ip, state: CONNECTING
Wait getting ip, state: CONNECTING
Wait getting ip, state: CONNECTING
Done. IP: 192.168.18.224
main_connection_init.
main conn connected
confirm hello: 1 
handshake done, keep-alive
GET /GrovePIR/approach

```

### 5. Repair Bricked Wio Link

Follow the steps below:

1. Download files:
    1. Flash tool: http://bbs.espressif.com/download/file.php?id=385 (only works with Windows)
    2. Firmware: [user1.bin](https://github.com/Seeed-Studio/Wio_Link/raw/master/users_build/local_user_00000000000000000000/user1.bin) [user2.bin](https://github.com/Seeed-Studio/Wio_Link/raw/master/users_build/local_user_00000000000000000000/user2.bin)
    3. Bootloader binary and other binaries: http://www.seeedstudio.com/wiki/images/4/4b/Esp8266sdk1.4.1.zip
2. Unzip .rar and .zip files
3. Install the driver for CP2102 ( Windows 7+ may install automatically) 
4. Open ESP FLASH DOWNLOAD TOOL V1.2
5. Configure like picture below
6. Click START
7. Press and hold FUNCTION key then press RESET key, then release both
8. The download should begin, if not, please redo step 6~7.

![](http://www.seeedstudio.com/wiki/images/7/7d/Esp_flash_download_tool_cinfig.png)

After this, you may add this node as a new one to your account with the mobile App.


### 6. Use Wio Link Offline

#### 6.1 Use Wio Link as Arduino

Please refer to https://github.com/esp8266/Arduino

#### 6.2 Use Wio Link's SDK and Program in Arduino-Style

The whole project's source code provides a good framework to native program instead of programing directly based on SDK. The benefits are:

* C++ environment
* Grove drivers ready
* Arduino style programing(setup and loop)
* Non-Makefile modification

##### Steps

1. Download the whole project
2. Enter users_build/local_user_00000000000000000000
3. Programe. Edit Main.cpp, you can also create new header files and source files in this directory. You can use the APIs from ESP's official SDK, also you can use the grove drivers delivered along with the project.
4. Finally execute '../../build_firmware.py'

##### How to use the build-in grove drivers

You can use the grove drivers in two ways.

No.1 is to let the grove invoked as Web of Thing, you can call the API endpoints through the server

To set the server ip address, you can perform a one time configuration with the mobile App, after this, the server's ip address has been stored in the flash until reflash esp_init_data_default.bin. The second method to change the server's ip address is to modify the source code. To do this, search "EEPROM.getDataPtr() + EEP_OTA_SERVER_IP" and "EEPROM.getDataPtr() + EEP_DATA_SERVER_IP" in the whole project and replace them with your ip address (deploy a private server or use seeed's servers).

With server ip set, edit connection_config.yaml. See "How to edit connection_config.yaml" below.

No.2 is to use the grove drive as native code

In this way, you can just copy the files under the grove's folder into users_build/local_user_00000000000000000000, then include the header file in your code and call functions. The makefile will automatically search the files under users_build/local_user_00000000000000000000.

##### How to edit connection_config.yaml

1. The indent of yaml file is 4 spaces
2. One more space must be appended to 'name:' tag
3. Refer to the templates of different peripherals

Digital IO:

    GroveRelay:
        name: Grove_Relay
        construct_arg_list:
            pin: 14

Analog:

    GroveAirQ:
        name: Grove - Air Quality Sensor
        construct_arg_list:
            pin: 17

I2C：

    GroveCompass111:
        name: Grove-3Axis Compass
        construct_arg_list:
            pinsda: 4
            pinscl: 5

The 1st line is the grove instance name, it takes legal characters same as C variables.

name tag should be copied from the //GROVE_NAME line in grove driver's header file. It will be used to search the driver files.


##### How to compile

There's a python script 'build_firmware.py' which helps to compile the project. build_firmware.py calls make to do the compilation and generates the variables needed by Makefile. It also reads in connection_config.yaml to determine which grove driver should be compiled and generates required files for compilation based on grove_drivers.json. grove_drivers.json is a database of all the grove drivers and can be regenerated by execute '../../scan_drivers.py'.  

    ../../scan_drivers.py

By default, it will compile both user1.bin and user2.bin. To speed up the compiling, you can export DEV environment variable to 1 to avoid compile user2.bin.

    export DEV=1
    ../../build_firmware.py

##### Notes

1. Never delay the loop over 20ms, that will cause the watchdog timeout
2. You can use Serial1.printf to print debugging messages, and view the messages through UART1 whose TX pin is 2.