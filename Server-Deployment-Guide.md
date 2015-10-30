# 1. Deploy with Docker

## 1.1 Get apache ready as the frond-end

We need the API calls ssl security enhenced. Apache's https support is production verified. Also, Apache is mostly default installed at linux servers, and port 80 is used by apache. So if we want to the APIs exposed to the standard 80/443 port, We need apache to be the reverse-proxy for pion one server.

### 1.1.1 Enable SSL for apache

Please refer to this web page for detailed guide: https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-ubuntu-14-04

### 1.1.2 Enable reverse-proxy for https and wss

Enable proxy module of apache:

    sudo a2enmod proxy
    sudo a2enmod proxy_http
    sudo a2enmod proxy_wstunnel

Add the following line to /etc/apache2/sites-available/default-ssl.conf:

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

Save and restart the apache server: sudo service apache2 restart

## 1.2 Pull down the image

    docker pull killingjacky/pion-one-server
    docker images

## 1.3 Start the container

    docker run -itd  --name p1 --restart=always -p 127.0.0.1:8080:8080 -p 8081:8081 -p 8000:8000 -p 8001:8001 -v /root/esp8266_iot_node killingjacky/pion-one-server
    docker ps -l

This will start a container from killingjacky/pion-one-server image, and run in daemon mode. The container will start automatically when the system boots up.

You can attach to the console of the container with:

    docker attach p1

Then edit the file /root/esp8266_iot_node/config.py with your domain / IP.

    vim /root/esp8266_iot_node/config.py

The server will automatically restart when it detected the file was modified.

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

You will notice in the above ‘Source’ is specifying the location on the host and ‘Destination’ is specifying the volume location inside the container. RW shows if the volume is read/write.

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

note: if you get error that "Python.h" not found, install the python-dev with:

    apt-get install python-dev

## 2.3 Clone the repositery

    git clone https://github.com/KillingJacky/esp8266_iot_node.git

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