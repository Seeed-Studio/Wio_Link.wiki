# 1. Deploy with Docker

## 1.1 Get apache ready as the frond-end

We need the API calls ssl security enhenced. Apache's https support is production verified. Also, Apache is mostly default installed at linux servers, and port 80 is used by apache. So if we want to the APIs exposed to the standard 80/443 port, We need apache to be the reverse-proxy for Wio Link server.

### 1.1.1 Enable SSL for apache

Please refer to this web page for detailed guide: https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-ubuntu-14-04

### 1.1.2 Enable reverse-proxy for https and wss

Enable proxy module of apache:

    sudo a2enmod proxy
    sudo a2enmod proxy_http
    sudo a2enmod proxy_wstunnel

Add the following lines to /etc/apache2/sites-available/default-ssl.conf:

                BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown

                ProxyRequests Off
                ProxyPreserveHost On
                <Proxy *>
                         Order deny,allow
                        Allow from all
                </Proxy>

                ProxyPass /v1/node/event ws://127.0.0.1:8080/v1/node/event
                ProxyPassReverse /v1/node/event ws://127.0.0.1:8080/v1/node/event

                ProxyPass /v1 http://127.0.0.1:8080/v1
                ProxyPassReverse /v1 http://127.0.0.1:8080/v1
                
Add the following lines to /etc/apache2/sites-available/000-default.conf:

		        ProxyRequests Off
		        ProxyPreserveHost On
		
		        ProxyPass /v1/node/resources http://127.0.0.1:8080/v1/node/resources
		        ProxyPassReverse /v1/node/resources http://127.0.0.1:8080/v1/node/resources

Save and restart the apache server: 

    sudo service apache2 restart

## 1.2 Pull down the image

    docker pull killingjacky/wio_link
    docker images


## 1.3 Start the container

    docker run -itd  --name p1 --restart=always -p 127.0.0.1:8080:8080 -p 8081:8081 -p 8000:8000 -p 8001:8001 -v /root/esp8266_iot_node killingjacky/wio_link
    docker ps -l

This will start a container from killingjacky/pion-one-server image, and run in daemon mode. The container will start automatically when the system boots up.

You can attach to the console of the container with:

    docker attach p1

Then edit the file /root/esp8266_iot_node/config.py with your domain / IP.

    vim /root/esp8266_iot_node/config.py

Restart the server:
    
    supervisorctl stop esp8266
    supervisorctl start esp8266

Then ctrl+p ctrl+q to quit the console. **Please note that do not use exit to logout the shell, that will cause the container stopped.**

If unfortunately you stopped the container, start it again with:

    docker start p1
    docker ps -l

## 1.4 Tip for backup

The container mounts a point of host system into /root/esp8266_iot_node dir of container. You can locate the volume on the host by utilizing the ‘docker inspect’ command.

    docker inspect p1

The output will provide details on the container configurations including the volumes. The output should look something similar to the following:

```json
...
Mounts": [
    {
        "Name": "fac362...80535",
        "Source": "/var/lib/docker/volumes/fac362...80535/_data",
        "Destination": "/root/esp8266_iot_node",
        "Driver": "local",
        "Mode": "",
        "RW": true
    }
]
...
```

You will notice in the above ‘Source’ is specifying the location on the host and ‘Destination’ is specifying the volume location inside the container. RW shows if the volume is readable/writable.

Then you can backup configurations and database.db if necessary.

# 2. Deploy Directly into Host Filesystem

## 2.1 ESP8266 cross-compile toolchain

Download the precompiled toolchain at the url showed at this page: http://arduino.esp8266.com/package_esp8266com_index.json

e.g. Ubuntu 12.04 (so as the following steps)

    cd /opt
    wget http://arduino.esp8266.com/linux64-xtensa-lx106-elf-gb404fb9.tar.gz
    tar -zxvf linux64-xtensa-lx106-elf-gb404fb9.tar.gz
    sudo vim /etc/profile
    #append the following line
    export PATH=$PATH:/opt/xtensa-lx106-elf/bin

Then save the file, logout and login, test if the PATH is set correctly by inputing:
    
    xtensa-lx106-elf-gcc -v

## 2.2 Python modules required

    pip install tornado
    pip install PyJWT
    pip install pycrypto
    pip install PyYaml
    pip install tornado-cors

note: if you get error that "Python.h" not found, install the python-dev with:

    apt-get install python-dev

## 2.3 Clone the repository

    git clone -b master https://github.com/Seeed-Studio/Wio_Link.git
    cd Wio_Link
    git submodule init
    git submodule update

Test running by:

    python ./server.py

Hope you get the log like this:

    SQLite version: 3.8.3.1

Run the scan script to scan all the grove drivers:

    python ./scan_drivers.py

Test building by:
 
    python ./build_firmware.py

Hope you get no errors.

## 2.4 Supervisor to run the server at startup

Install supervisor by:

    apt-get install supervisor

Then you need to create a config file for the server process:

    vim /etc/supervisor/conf.d/esp8266_server.conf

```shell
[program:esp8266]
directory=/root/esp8266_iot_node/
command=python /root/esp8266_iot_node/server.py 
autorestart=true
user=root
redirect_stderr=true
stdout_logfile=/root/supervisor_log/log.txt
stderr_logfile=/root/supervisor_log/err.txt
environment=PATH="/opt/xtensa-lx106-elf/bin:%(ENV_PATH)s"
```

Start the process by: 
  
    sudo mkdir -p /root/supervisor_log
    sudo supervisorctl start esp8266

## 2.5 Apache as the front-end portal

Refer to [#1.1](Server-Deployment-Guide#11-get-apache-ready-as-the-frond-end)

## 2.6 Block 8080 port

At last we need blocking the HTTP accesses to 8080 port which bypassed the reverse-proxy.

Install the firewall and configure the blocking rules:

    apt-get install ufw
    ufw default allow    #take care about this, you need run this before ufw enable, or you'll get lost control of your server because the ssh connection port is blocked too
    ufw deny 8080
    ufw enable
    ufw status
    supervisorctl restart esp8266    #the firewall rules take effect only after restart of server.py
    
    
# 3. Deploy a Local Lean Data Exchange Server

Imagine such an application scenario: The network between users' and Wio Link server (official) is not so smooth but users' application requires the data exchange fast. The user wants to deploy a local server, but the target machine is not a powerful computer, e.g. Raspberry Pi.

In this situation, user can deploy a lean data exchange server locally, but still use the compilation server provided by SEEED.

Wio Link connects servers in two channels. One is for OTA, another is for data query and event delivery. The OTA channel is only used when Wio Link's firmware is being updated. In other time, Wio Link uses data exchange channel to communicate with upper application caller.

Before we dive into detailed guide, please notice first that the local lean server will conflict with the full function server because they use the same network port. So if you already deployed a full function server, please don't install lean server at the same machine. 
 
## 3.1 How to deploy?

step 1) The python env needs to be ready, and then install the python modules.

    pip install tornado
    pip install pycrypto
    pip install tornado-cors

step 2) Download file [server_lean.py](https://raw.githubusercontent.com/Seeed-Studio/Wio_Link/master/server_lean.py)

step 3) If you want to encrypt the communication, a web sever is still needed to serve as the front-end. Refer to [#1.1](Server-Deployment-Guide#11-get-apache-ready-as-the-frond-end). In a trusted LAN network, you can leave the server exposed. This means you only need one single file server_lean.py.

## 3.2 How to start the lean server?

The lean server can run in two modes: online mode and offline mode. If it works in the online mode, at the beginning of startup process, the server will connect to the Main Server (OTA server, where the user information and nodes information are stored) to pull down the nodes information including the encryption keys. Then store these information in a local file for offline use. If the server works in the offline mode, it reads in the stored information at the beginning.

**Change the configuration**

```python
########################################
#Configurations
#Set the OTA server which is used by the Wio Links
#This script will connect to OTA server to fetch node informations.
#Options: china, international, custom
OTA_SERVER='china'
#Set the address of the OTA server if OTA_SERVER is set to 'custom'
#Only applies when OTA_SERVER='custom'
CUSTOM_OTA_SERVER_ADDR='https://192.168.31.126'

#Set the accounts which will be used when logging in the OTA server
#Set each account with a key-value pair in which the pattern is email:password
ACCOUNTS={'email@example.com':'password', 'email2@example.com':'password'}
```

**Start the server**

Online mode:

    python ./server_lean.py &

Offline mode:

    python ./server_lean.py --mode=offline &
    
## 3.3 How to tell the node to connect the lean server?


For Android: 

Step 1) Left sweep on a **online** Wio item.

Step 2) Click "Setting".

Step 3) Switch on "Exchange Server" and input the URL of your lean server, it's http://ip-address:8080 by default.

![image](http://www.seeedstudio.com/wiki/images/4/49/QQ20160427-0.png)

For iOS:

![image](http://www.seeedstudio.com/wiki/images/1/11/QQ20160427-1.png)






