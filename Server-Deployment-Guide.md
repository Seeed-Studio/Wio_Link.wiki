# 1. ESP8266 cross-compile toolchain

Download the precompiled toolchain at the url showed at this page: http://arduino.esp8266.com/package_esp8266com_index.json

e.g. Ubuntu 12.04

    cd /opt
    wget http://arduino.esp8266.com/linux64-xtensa-lx106-elf-gb404fb9.tar.gz
    tar -zxvf linux64-xtensa-lx106-elf-gb404fb9.tar.gz
    sudo vim /etc/profile
    #append the following line
    export PATH=$PATH:/opt/xtensa-lx106-elf/bin

Then save the file, logout and login, test if the PATH is set correctly by inputing:
    
    xtensa-lx106-elf-gcc -v

# 2. Python modules required

    pip install tornado
    pip install PyJWT
    pip install pycrypto

note: if you get error that "Python.h" not found, install the python-dev with:

    apt-get install python-dev

# 3. Clone the repositery

    git clone https://github.com/KillingJacky/esp8266_iot_node.git

Test running by:

    python ./server.py

Hope you get the log like this:

    SQLite version: 3.8.3.1

Test building by:
 
    python ./build_firmware.py

Hope you get no errors.

# 4. Supervisor to run the server at startup

Install supervisor by:

    apt-get install supervisor

Then you need to create a config file for the server process:

    vim /etc/supervisor/conf.d/esp8266_server.conf

    [program:esp8266]
    command=python /root/esp8266_iot_node/server.py -log_file_prefix=/root/esp8266_iot_node/server.log
    autorestart=true
    user=root

Start the process by: 
  
    sudo supervisorctl start esp8266

