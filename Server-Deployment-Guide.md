# 1. Deploy with Docker

## 1.1 Get apache ready as the frond-end

We need the API calls ssl security enhenced. Apache's https support is production verified. Also, Apache is mostly default installed at linux servers, and port 80 is used by apache. So if we want to the APIs exposed to the standard 80/443 port, We need apache to be the reverse-proxy for Wio Link server.

### 1.1.1 Enable SSL for apache

Please refer to this web page for detailed guide: https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-ubuntu-14-04

### 1.1.2 Enable reverse-proxy for https and wss

Enable proxy module of apache:

```shell
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
```

Add the following lines to /etc/apache2/sites-available/default-ssl.conf:

```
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
```
Add the following lines to /etc/apache2/sites-available/000-default.conf:
```
                ProxyRequests Off
                ProxyPreserveHost On

                ProxyPass /v1/node/resources http://127.0.0.1:8080/v1/node/resources
                ProxyPassReverse /v1/node/resources http://127.0.0.1:8080/v1/node/resources
```

Save and restart the apache server:
```
sudo service apache2 restart
```

## 1.2 Pull down the image

```
docker pull killingjacky/wio_link
```

If you're running this on an ARM (armv7 / armhf) platform e.g. Raspberry Pi

```
docker pull armhf.registry.marina.io/killingjacky/wio_link
```

Then confirm that the image has been pulled down successfully

```
docker images
```

## 1.3 Start the container

```
docker run -itd --name wio --restart=always -p 127.0.0.1:8080:8080 -p 8081:8081 -p 8000:8000 -p 8001:8001 -v /root/wio killingjacky/wio_link
```

Or for ARM platform

```
docker run -itd --name wio --restart=always -p 127.0.0.1:8080:8080 -p 8081:8081 -p 8000:8000 -p 8001:8001 -v /root/wio armhf.registry.marina.io/killingjacky/wio_link
```

This will start a container from `killingjacky/wio_link`  image, and run it in daemon mode. The container will start automatically when the system boots up.

```
docker ps -l    #To confirm that a container named wio is running right there.
```
Then you can attach to the console of the container with:
```
docker attach wio
```

Then edit the file /root/wio/config.py with your domain / IP.
```
vim /root/wio/config.py
```

Restart the server:
```
supervisorctl restart wio
```
Then ctrl+p ctrl+q to quit the console. **Please note that do not use `exit` to logout the shell, that will cause the container stopped.**

If unfortunately you stopped the container, start it again with:

```shell
docker start wio
```

Some public cloud docker container service may have healthy checking functionality, and may assume falsely that the command in this Wio Link container has exit. In this case, please specify the following command as the container `Command` parameter in the GUI/Console provided by this public cloud service:

    python /root/wio/server.py

## 1.4 Tip for backup

The container mounts a point of host system into /root/wio dir of container. You can locate the volume on the host by utilizing the ‘docker inspect’ command.

    docker inspect wio

The output will provide details on the container configurations including the volumes. The output should look something similar to the following:

```json
...
Mounts": [
    {
        "Name": "fac362...80535",
        "Source": "/var/lib/docker/volumes/fac362...80535/_data",
        "Destination": "/root/wio",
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

Download the precompiled toolchain at the url showed at this page: https://arduino.esp8266.com/stable/package_esp8266com_index.json

e.g. Ubuntu 18.04 (so as the following steps)

```shell
cd /opt
sudo wget https://github.com/esp8266/Arduino/releases/download/2.3.0/linux64-xtensa-lx106-elf-gb404fb9.tgz
sudo tar zxvf linux64-xtensa-lx106-elf-gb404fb9.tgz
sudo vim /etc/profile
#append the following line
export PATH=$PATH:/opt/xtensa-lx106-elf/bin
```

Then save the file, logout and login, test if the PATH is set correctly by inputing:

```shell
xtensa-lx106-elf-gcc -v
```

## 2.2 Python modules required

```shell
sudo apt install python-pip
sudo pip install 'tornado<5'
sudo pip install PyJWT
sudo pip install pycrypto
sudo pip install PyYaml
sudo pip install tornado-cors
sudo pip install psutil
```

note: if you get error that "Python.h" not found, install the python-dev with:

```shell
sudo apt-get install python-dev
```

## 2.3 Clone the repository

    cd
    sudo apt install git
    git clone -b master https://github.com/Seeed-Studio/Wio_Link.git
    cd Wio_Link
    git submodule init
    git submodule update

Test running by:

    python ./server.py

Hope you get the log like this:

    SQLite version: 3.16.2

Run the scan script to scan all the grove drivers:

    python ./scan_drivers.py

Test building by:

    python ./build_firmware.py

Hope you get no errors.

## 2.4 Supervisor to run the server at startup

Install supervisor by:

```shell
sudo apt-get install supervisor
```

Then you need to create a config file for the server process:

```shell
vim /etc/supervisor/conf.d/wio_server.conf
```

```shell
[program:wio]
directory=/root/wio/
command=python /root/wio/server.py
autorestart=true
user=root
redirect_stderr=true
stdout_logfile=/root/supervisor_log/log.txt
stderr_logfile=/root/supervisor_log/err.txt
environment=PATH="/opt/xtensa-lx106-elf/bin:%(ENV_PATH)s"
```

Start the process by:

```shell
sudo mkdir -p /root/supervisor_log
sudo supervisorctl start wio
```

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
    supervisorctl restart wio    #the firewall rules take effect only after restart of server.py


​
# 3. Deploy a Local Lean Data Exchange Server

Imagine such an application scenario: The network between users' and Wio Link server (official) is not so smooth but users' application requires the data exchange fast. The user wants to deploy a local server, but the target machine is not a powerful computer, e.g. Raspberry Pi.

In this situation, user can deploy a lean data exchange server locally, but still use the compilation server provided by SEEED.

Wio Link connects servers in two channels. One is for OTA, another is for data query and event delivery. The OTA channel is only used when Wio Link's firmware is being updated. In other time, Wio Link uses data exchange channel to communicate with upper application caller.

Before we dive into detailed guide, please notice first that the local lean server will conflict with the full function server because they use the same network port. So if you already deployed a full function server, please don't install lean server at the same machine.

## 3.1 How to deploy?

step 1) The python env needs to be ready, and then install the python modules.

    pip install 'tornado<5'
    pip install pycrypto
    pip install tornado-cors

step 2) Download file [server_lean.py](https://raw.githubusercontent.com/Seeed-Studio/Wio_Link/master/server_lean.py)

step 3) If you want to encrypt the communication, a web sever is still needed to serve as the front-end. Refer to [#1.1](Server-Deployment-Guide#11-get-apache-ready-as-the-frond-end). In a trusted LAN network, you can leave the server exposed. This means you only need one single file server_lean.py.

## 3.2 How to start the lean server?

The lean server can run in two modes: online mode and offline mode. If it works in the online mode, at the beginning of startup process, the server will connect to the Main Server (OTA server, where the user information and nodes information are stored) to pull down the nodes information including the encryption keys. Then store these information in a local file for offline use. If the server works in the offline mode, it reads in the stored information at the beginning.

### 3.2.1 Modify the configuration

Open server_lean.py with your favorite editor, and modify the configuration section.

```python
########################################
#Configurations
#
#Set the OTA server which is used by the Wio Links
#This script will connect to OTA server to fetch node informations.
#Options: chinese, global_old, global_new, customize
OTA_SERVER='customize'

#Set the tokens when seeed server(chinese, global new and old),
#Get token from https://wio.seeed.io/login
#Note: all seeed server have same user token
TOKENS = ["your token"]

#Set the address of the OTA server if OTA_SERVER is set to 'customize'
#Only applies when OTA_SERVER='customize'
CUSTOM_OTA_SERVER_ADDR='http://192.168.31.12:8080'

#Set the accounts which will be used when logging in the OTA server
#Set each account with a key-value pair in which the pattern is email:password
ACCOUNTS={'email':'password'}

########################################
```

#### 3.2.1.1 Connect to a full private server

If you deployed a full private server, you can configure the lean server to connect it. You need to modify 3 lines

- `OTA_SERVER='customize'`
- `CUSTOM_OTA_SERVER_ADDR='URL-of-your-private-server'` e.g. http://192.168.31.12:8080
- `ACCOUNTS={'email':'password'}`

#### 3.2.1.2 Connect to a SEEED server

As the SEEED servers refer user database from bazaar, you need to get a access token via this web page - https://wio.seeed.io/login. After logging in, the web page will display some text like

`{"token": "<token>", "user_id": #########}`

Set down the `<token>` part which will be used in next step.

Modify the following lines

- `OTA_SERVER='global_new'` This varies with your server choice.
- `TOKENS = ["your token"]` Replace "your token" with the `<token>` you just set down

**Start the server**

Online mode:

    python ./server_lean.py &

Offline mode:

    python ./server_lean.py --mode=offline &

# 4. How to Use the Local Servers
## 4.1 How to use the full private server?

You can configure your App to communicate with the private server with the following steps.

1. Logout your App if you already logged into one of the Seeed servers.
2. At the login interface, click "Server Location"
3. Select "Customize Server", and then input the URL of your private server. e.g. http://your-ip-address:8080 or https://your-ip-address . Then "Save".
4. Sign up new account and login.

This is the video tutorial - https://youtu.be/qIdtKa0-xvs

## 4.2 How to use the local lean server?

When adding a new Wio device, the default data exchange server is the same as the OTA server. To let the Wio device exchange data via your local lean server, you can configure with the App.

This is the video tutorial - https://youtu.be/y_X_cUtbRGs





