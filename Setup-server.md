## Setup Ubuntu Server

Source: https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04

1) Google Cloud Platfrom
2) Compute Engine
3) VM Instance - Create instance
3.1) Machine type - micro (1 shared vCPU)
3.2) Ubuntu 18.04 LTS Minimal - 20GB SSD
3.3) Allow HTTPS traffic
3.4) Delete prevention

## Setup domain name

Source: https://www.digitalocean.com/docs/networking/dns/quickstart/

* Namecheap
* Cloudflare

## Ubuntu VNC Server

Source: https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04

### Install

```sh
sudo apt update
```
#### Breakdown:
* sudo: super user do (admin)
* apt: package manager command (apt combines apt-get and apt-cache commands and sets nice defaults like progress bar and num of packages installed)
* update: Refreshes repository index

```sh
sudo apt upgrade
```
#### Breakdown:
* upgrade: Upgrades all upgradable packages

Packages repo site: https://packages.ubuntu.com/

```sh
sudo apt install xfce4 xfce4-goodies tightvncserver nano
```
#### Breakdown:
* install: all the following packages needs to be intalled
* xfce4: Meta-package for the Xfce Lightweight Desktop Environment (File Manager, Panel, Session Manager, Settings, etc.)
* xfce4-goodies: enhancements for the Xfce4 Desktop Environment (clipboard, terminal, etc.)
* tightvncserver: virtual network computing server software
* text editor

TODO: autocopysel (clipboard copy paste library)

### VNC server setup

1) Start
```sh
vncserver
```

2) Enter password and set view-only password to NO

3) 1 represents the number of vnc server running
```sh
vncserver -kill :1 
```

4) Copy of your existing/default VNC configuration
```sh
cp ~/.vnc/xstartup ~/.vnc/xstartup_backup
```

5) Edit default config
```sh
nano ~/.vnc/xstartup
```

6) Edit file
```sh
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
```

7) Then hit Ctrl + X, and then Y to save and exit Nano

8) Start server again (higher resolution and color depth can degrade performance)
```sh
vncserver -geometry 1280x720 -depth 24
```

### SSH Tunnel for VNC on Windows Client and VNC viewer

1) Download and install PuTTY from https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
Putty setup: https://www.snel.com/support/install-vnc-ubuntu-16-04/ OR https://www.smarthomebeginner.com/setup-vnc-server-on-ubuntu-linux/
2) Download and install RealVNC from https://www.realvnc.com/en/connect/download/vnc/windows/

### Autostart VNC Server using SystemD Service

1) Create service file
```sh
nano /etc/systemd/system/vncserver@.service
```

2) Edit
```sh
[Unit]
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=USER
Group=USER
WorkingDirectory=/home/USER

PIDFile=/home/USER/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1280x720 :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

3) Replace USER with your username

4) Press Ctrl+X, Y, and finally Enter to save and exit nano editor

5) Reload services
```sh
sudo systemctl daemon-reload
```

6) Start VNC Server as service
```sh
sudo systemctl enable vncserver@1.service
```

7) Start
```sh
sudo systemctl start vncserver@1.service
```

8) Check status
```sh
sudo systemctl status vncserver@1
```

9) Stop if needed
```sh
sudo systemctl stop vncserver@1.service
```

### Install apps

1) VS Code
2) Chrome

### Mobile VNC client

* RealVNC for Android
* SSH client for Android

## Setup Nginx Web Server

Source: https://medium.com/@panzelva/deploying-express-js-website-to-vps-with-nginx-pm2-and-ubuntu-18-04-8c5d32593211
Source: https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04
Repo: https://github.com/FranciscoKnebel/nginx-reverseproxy
Source: https://www.digitalocean.com/community/questions/two-different-node-apps-with-two-different-domains-in-one-droplet

Example: https://serverfault.com/questions/898108/nginx-node-api-in-subfolder-and-static-files-on
```text
server {
    listen 80;
    server_name nean.io www.nean.io;
    index index.html;
    root /var/www/nean.io;

    # Static files (example: https://medium.com/@anasecn/how-to-serve-an-angular-app-with-node-js-api-on-a-nginx-server-ca59de51850)
    location / {
        # First attempt to serve request as file, then as directory, then fall back to displaying the index.html
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        # Forward to this address (TODO: check trailing forward slash)
        proxy_pass http://localhost:3000;

        # TODO: setup http2
    	proxy_http_version 1.1;

        # Set host header
    	proxy_set_header Host $host;

        # List of IP addresses
    	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Log IP on nginx proxy server
        proxy_set_header X-Real-IP $remote_addr;

        # HTTP or HTTPS?
        proxy_set_header X-Forwarded-Proto $scheme;

        # CORS https://www.digitalocean.com/community/questions/allow-cors-origin-for-node-angular-api-on-nginx


    	# proxy_set_header X-NginX-Proxy true;
    	proxy_set_header Upgrade $http_upgrade;
    	proxy_set_header Connection "upgrade";
    	# proxy_max_temp_file_size 0;
    	# proxy_redirect off;
    	# proxy_read_timeout 240s;
        # TODO: proxy_cache_bypass $http_upgrade;
    }
}
```
Property descriptions: http://tjluis.blogspot.com/2014/04/nginx-config-file-with-comment-for.html
Setup multiple apps: https://www.digitalocean.com/community/questions/setting-up-multiple-nodejs-applications-using-nginx-vitual-hosts
Setup pm2: https://medium.com/today-i-learned-chai/setup-node-js-application-with-pm2-and-nginx-72840f44ea73
TODO: check Web Sockets
Proxy learning: https://www.digitalocean.com/community/tutorials/understanding-nginx-http-proxying-load-balancing-buffering-and-caching

## Setup Nginx with Let's Encrypt (HTTPS certificate)

Source: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04

## Setup Nginx with HTTP/2

Source: https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-with-http-2-support-on-ubuntu-18-04

## Setup Node.js

Source: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-18-04
Extra: https://medium.com/the-node-js-collection/switching-from-cluster-module-to-pm2-rabbitmq-in-node-js-d0cce5eb96f4

### Setup DEV environment

### Automatic build and deploy if pushed to DEV

Source: https://medium.com/@riyadhalnur/managing-and-deploying-nodejs-apps-with-pm2-173fbc7d3f95

### Setup logs

## Setup Neo4j

### Set different user

### Setup periodic backups

## Setup RabbitMQ

### Set different user

## Setup Reddis

# Top things to check

Source: https://hashnode.com/post/10-things-you-shouldnt-do-while-running-nodejs-in-production-cisab2fyu0s9oth5341faywcw