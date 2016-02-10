# Deployment (self hosted server)
This page concerns the deployment of our application ('MilliWS') in a production environment based on an Arch-Linux VPS.

To have our meteor application hosted on this distribution, securing it and to be able to scale it up later, we need the following software components:

* **MongoDB** (with Replica Sets) : to store the data
* **NodeJS** : to execute the server code
* **Npm** : a package manager to take care of our module dependencies
* **Iptables** : as a firewall protecting the server & application
* **NginX** : as a proxy to our application, so as not to expose it directly

Following is a description of the different steps involved in setting up such a server.
_Please note that all ports, paths and other specific configuration options are given as defaults and should be adapted where necessary to your own system and desires._

## TODO

* run the process with non-root user: meteor
* MilliWS service should depend on MongoDB & NginX services (adapt doc too)
* revise the mongodb creation & configuration based on the mjsMongoDB repository docker file

## Updating the host OS
```shell
$ pacman -Syu
```

## Installing MongoDB
```shell
$ pacman -Sy community/mongodb
$ pacman -Sy mongodb-tools
$ systemctl enable mongodb
```

_**NB**: mongoDB 3+ uses a new configuration file format (YAML)_

You can find the mongo configuration file by looking at the mongodb service and the launch command:

```shell
$ cat /usr/lib/systemd/system/mongodb.service
ExecStart=/usr/bin/mongod --quiet --config /etc/mongodb.conf
```

The new content of `/etc/mongodb.conf` in YAML:

```
processManagement:
  fork: true
net:
  bindIp: 127.0.0.1
  port: 27017
storage:
  dbPath: /var/lib/mongodb
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
storage:
  journal:
    enabled: true
replication:
  replSetName: meteor
```

_**ATT:** systemd services, by default, have a `Type=simple`.
If you setup _mongod_ to fork as is done in the configuration file above, you **must** update the service definition file to mention `Type=forking`. If you don't, every time mongodb start will fork and the service is killed!_

Edit the `/usr/lib/systemd/system/mongodb.service` and make sure you define:

```
[Service]
Type=forking
PIDFile=/var/lib/mongodb/mongod.lock
```

Now, start MongoDB service & check its status:

```shell
$ systemctl start mongodb
$ systemctl status mongodb
```

Log to mongo & setup the replica set for meteor:

```shell
$ mongo

> var config= {_id:"meteor",members: [{_id:0,host:"127.0.0.1:27017"}]}
> rs.initiate(config)
```

## Npm & NodeJS

```
$ pacman -Sy community/npm
$ pacman -Sy community/nodejs
```

## Meteor installation
_Optional - not recommended_

If you want to build the application on the server, you need *Git* and from *base-devel* the following packages: *make* & *gcc*. 

You should than install meteor as is shown below:

```shell
$ curl https://install.meteor.com | sh
```

You have to checkout the project & build it:

```shell
$ git clone https://github.com/ecbsdmx/milliws.git
$ cd milliws
$ meteor build --server http://localhost:80 --directory ~/tmp/milliws-build --architecture os.linux.x86_64
```

## Deployment
Once the project is built, it is time to take the bundle and deploy it.
Here is the installation tree after copying the bundle to the `/opt/milliws` folder:

```shell
/opt
└── milliws
    ├── app
    │   ├── main.js
    │   ├── programs
    │   │   ├── server
    │   │   └── web.browser
    │   ├── README
    │   ├── server
    │   └── star.json
    └── start.sh
```

Using the bundle as it is built, on Arch-linux at least, it will probably fail to run... It seems that the *fibers* package is not the right one deployed for the architecture; we have to do the following in order to set it up properly:
There seems also to be a problem with the *bcrypt* module; To solve it, do the following:

Executing the following fix script from the `/opt/milliws` folder resolves the issue:

```shell
#!/bin/bash
cd npm/programs/server/

npm install
npm uninstall fibers
npm install fibers
rm –r npm/npm-bcrypt/node_modules/bcrypt
npm install bcript

cd -
```

Supposing the values for the exported variables below are adapted to your needs, you can now test-run the application as such:

```shell
$ cd app
$ export ROOT_URL=http://milliws.tzaphproject.net
$ export MONGO_URL=mongodb://127.0.0.1:27017/meteor
$ export MONGO_OPLOG_URL=mongodb://127.0.0.1:27017/local
$ export PORT=80
$ node main.js
```

# Setting up MilliWS as a service
Typically, one would use *Meteor-up* to deploy, run and monitor the application. However, it does not support Arch-linux with *systemd* and *pacman* but rather *upstart* & *dpkg*.
Since Ubuntu is going to migrate to systemd anytime now, I have made the choice to use *systemd* and create a service for MilliWS that depends on MongoDB.

I am using a simple shell script that prepares the environment, creates a PID file for monitoring the process and spawns the node process for the application (server) using `exec`.
_**NB**: `exec` will actually spawn the process without forking it and thus will re-use the same PID._

Once that all the above is correctly setup, I create a milliws.service file configured to start the script, monitor the process & re-start it on failure:

#### /usr/lib/systemd/system/milliws.service

```
[Unit]
Description=MilliWS : Performance and reliability of SDMX 2.1 RESTful web services monitoring tool.
Requires=mongodb.service
After=mongodb.service
 
[Service]
#User=meteor
Type=simple
ExecStart=/opt/milliws/start.sh
PIDFile=/var/run/milliws.pid
 
TimeoutStartSec=5
Restart=on-failure
RestartSec=2
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=milliws
 
[Install]
WantedBy=multi-user.target
``` 

#### /opt/milliws/start.sh

```shell
#!/usr/bin/sh

NAME=milliws
username=meteor
apppath=/opt/milliws/app
pidfile=/var/run/$NAME.pid

if [ -f $pidfile ]; then
  read pid < $pidfile
else
  pid=""
fi

if [ "$pid" != "" ]; then
  kill -9 $pid
  pid=""
  rm $pidfile
fi

echo $$ > $pidfile

export ROOT_URL="http://milliws.tzaphproject.net"
export MONGO_URL="mongodb://127.0.0.1:27017/meteor"
export MONGO_OPLOG_URL="mongodb://127.0.0.1:27017/local"
export BIND_IP=127.0.0.1
export PORT=3000

cd $apppath
exec node main.js

rm $pidfile
```

# Install & configure NginX 
Install nginx as a proxy in front of the meteor application and prepare folder structure.

```
$ pacman -Sy nginx
$ mkdir /etc/nginx/servers-available
$ mkdir /etc/nginx/servers-enabled
$ touch /etc/nginx/servers-available/milliws.conf
$ systemctl enable nginx
```

Edit the various configuration files to be as follows:
#### /etc/nginx/nginx.conf

```NGinx
#user html;
worker_processes  2;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    gzip  on;
    gzip_comp_level 2;
    gzip_min_length 1000;
    gzip_proxied  expired no-cache no-store private auth;
    gzip_types  text/plain application/x-javascript text/xml application/xml;

    server {
        listen       80;
        server_name  localhost;

        location / {
            root   /srv/http;
            index  index.html index.htm;
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html                                                                                               [15/70]
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   /srv/http/html;
        }
    }
    include servers-enabled/*.conf;
}
```

_**NB:** The CPU has been set to 2 as this VPS has 2 available._
_**NB:** The number of worker connections has been set to 1024 because `ulimil -l` returned 1024._
_**NB:** The last line is very important to load the configuration for milliws._

#### /etc/nginx/servers-available/milliws.conf

```NGinx
map $http_upgrade $connection_upgrade {
  default upgrade;
  ''      close;
}

# the Meteor / Node.js app server
server {
  server_name milliws.tzaphproject.net;

  access_log /var/log/nginx/milliws.access;
  error_log /var/log/nginx/milliws.error error;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header X-Real-IP $remote_addr;  # http://wiki.nginx.org/HttpProxyModule
    proxy_set_header Host $host;  # pass the host header - http://wiki.nginx.org/HttpProxyModule#proxy_pass
    proxy_http_version 1.1;  # recommended with keepalive connections - http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_http_version
    # WebSocket proxying - from http://nginx.org/en/docs/http/websocket.html
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
  }
}
```

Enable the server you just configured, start nginx & check its status:

```shell
$ cd  /etc/nginx/servers-enabled
$ ln -s /etc/nginx/servers-available/milliws.conf
$ systemctl start nginx
$ systemctl status nginx
```

Congratulations, you should now have a fully functional server.
If you run `netstat -nltpu` you should see something similar to the following:

```
Active Internet connections (only servers) 
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name     
tcp        0      0 127.0.0.1:27017         0.0.0.0:*               LISTEN      22940/mongod         
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      19852/nginx: master  
tcp        0      0 127.0.0.1:3000          0.0.0.0:*               LISTEN      23032/node           
[...]
```

Your firewall configuration should look something like the following:

```
Chain INPUT (policy DROP 0 packets, 0 bytes) 
 pkts bytes target     prot opt in     out     source               destination          
 416K   74M ACCEPT     all  --  lo     *       0.0.0.0/0            0.0.0.0/0            
   30  1887 DROP       all  --  *      *       0.0.0.0/0            0.0.0.0/0            ctstate INVALID 
 172K  329M ACCEPT     all  --  *      *       0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED 
  159  8880 ACCEPT     tcp  --  ens192 *       0.0.0.0/0            123.45.678.90        tcp dpt:22 
 1168 71396 ACCEPT     tcp  --  ens192 *       0.0.0.0/0            123.45.678.90        tcp dpt:80 
   83  4820 ACCEPT     tcp  --  ens192 *       0.0.0.0/0            123.45.678.90        tcp dpt:443 
35851 1217K            icmp --  *      *       0.0.0.0/0            0.0.0.0/0            icmptype 8 recent: SET name: ping_limiter side: source mask: 255.255.255.255 
    0     0 DROP       icmp --  *      *       0.0.0.0/0            0.0.0.0/0            icmptype 8 recent: UPDATE seconds: 4 hit_count: 6 name: ping_limiter side: source mask: 255.255.255.255 
35851 1217K ACCEPT     icmp --  *      *       0.0.0.0/0            0.0.0.0/0            icmptype 8 
    0     0 ACCEPT     icmp --  *      *       0.0.0.0/0            0.0.0.0/0            icmptype 8 ctstate NEW 
 5543 1510K DROP       all  --  *      *       0.0.0.0/0            0.0.0.0/0            
[...]

```
