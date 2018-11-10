# Google Cloud (VM), Ubuntu server, Xfce4, VNC server, Putty SSH, Git, NGINX, Angular CLI, Node PM2, Docker, Neo4j, RabbitMQ

## File destinations
* NGINX: /etc/nginx/sites-avialable/
* Node web: /var/www/<SITE_NAME>/
* Neo4j: /home/<USERNAME>/neo4j/<SITE_ENVIRONMENT>/
* RabbitMQ: 
* VNC: /home/<USERNAME>/.vnc/ 
* PM2: /home/<USERNAME>/.pm2/ 

## PORTS:
### nean.io
* Node web: 3001
* Node worker: 3002
* Neo4j browser: 7474
* Neo4j: 7687
* RabbitMQ: ***

### dev.nean.io
* Node web: 3003
* Node worker: 3004
* Neo4j browser: 7475
* Neo4j: 7688
* RabbitMQ: ***

## Setup Ubuntu Server

Source: https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04

1) Google Cloud Platfrom
2) Compute Engine
3) VM Instance - Create instance
    1) Machine type - micro (1 shared vCPU)
    2) Ubuntu 18.04 LTS Minimal - 20GB SSD
    3) Allow HTTPS traffic
    4) Advanced
        1) Management: Enable deletion protection
        1) Networking: Static external IP

### Why Google CLoud VM:
Heroku charges $7 per instance that doesn't go to sleep after 30 minutes. That means if I want 3 instances, 2 for load balancing and zero downtime updates and 1 for the background worker process I have to pay $21. The VM is $25 and more or less 7 instances can be run on it.

### Why not use the f1-micro/.....:
When building the client project with the Angular CLI the server freezes and a possible cause is the shared CPU because it doesn't happen with the standard machine types.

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
sudo apt install xfce4 xfce4-goodies tightvncserver nano firefox
```
#### Breakdown:
* install: all the following packages needs to be intalled
* xfce4: Meta-package for the Xfce Lightweight Desktop Environment (File Manager, Panel, Session Manager, Settings, etc.)
* xfce4-goodies: enhancements for the Xfce4 Desktop Environment (clipboard, terminal, etc.)
* tightvncserver: virtual network computing server software
* text editor
* firefox browser

TODO: autocopysel (clipboard copy paste library)

### VNC server setup

Source: https://www.smarthomebeginner.com/setup-vnc-server-on-ubuntu-linux/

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
xsetroot -solid grey
/etc/X11/Xsession
export XKL_XMODMAP_DISABLE=1
startxfce4 &
```

7) Then hit Ctrl + X, and then Y to save and exit Nano

8) Start server again (higher resolution and color depth can degrade performance)
```sh
vncserver -geometry 1280x720 -depth 24
```

### SSH Tunnel for VNC on Windows Client

1) Go to https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

2) Download and install PuTTY and puttygen.exe

3) Open puttygen
  * Click "Generate"
  * Key comment = <USERNAME> eg. bob
  * Click "Save private key" and use in PuTTY connection utility
  * Copy public key and add to Google Compute allowed SSH keys for your instance via the web console

4) Open PuTTY
  1) Session
    * Host Name (or IP address) = <USERNAME>@<SERVER_IP_ADDRESS> eg. bob@35.225.150.147
    * Port = 22
  2) Connection > SSH > Auth
    * Private key file for authentication
    * Click "Browse" and choose previously generated private key
  3) Connection > SSH > Tunnels
    * Source port = 5901
    * Destination = localhost:5901
    * Click "Add"
  4) Session
    * Saved sessions = vnc
    * Click "Save"
  5) Click "Open" at the bottom
  6) Enter password for instance in console

### VNC viewer

1) Download and install RealVNC from https://www.realvnc.com/en/connect/download/vnc/windows/

2) VNC server address = localhost:5901

### Mobile VNC client

* RealVNC for Android
* SSH client for Android

## Setup Nginx Web Server

Source: https://medium.com/@panzelva/deploying-express-js-website-to-vps-with-nginx-pm2-and-ubuntu-18-04-8c5d32593211

Source: https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04

Repo: https://github.com/FranciscoKnebel/nginx-reverseproxy

Source: https://www.digitalocean.com/community/questions/two-different-node-apps-with-two-different-domains-in-one-droplet

1) Install
```sh
sudo apt install nginx
```
2) Test
```sh
sudo nginx -v
```

Example: https://serverfault.com/questions/898108/nginx-node-api-in-subfolder-and-static-files-on

1) Create /etc/nginx/sites-available/nean.io
```text
server {
    listen 80 default_server;
    # IPv6 addresses
    listen [::]:80 default_server;

    server_name nean.io www.nean.io;

    root /var/www/nean.io/prod/dist/client;

    access_log /var/log/nean.io/nginx.access.log;
    error_log  /var/log/nean.io/nginx.error.log;

    include snippets/static-files.conf;

    location /api/ {
        proxy_pass http://localhost:3010;
        include snippets/api-params.conf;
    }
}
```

2) Create /etc/nginx/sites-available/dev.nean.io
```text
server {
    listen 80;
    # IPv6 addresses
    listen [::]:80;

    server_name dev.nean.io;

    root /var/www/nean.io/dev/dist/client;

    access_log /var/log/dev.nean.io/nginx.access.log;
    error_log  /var/log/dev.nean.io/nginx.error.log;

    include snippets/static-files.conf;

    location /api/ {
        proxy_pass http://localhost:3020;
        include snippets/api-params.conf;
    }
}
```

3) Create static-files.conf
```text
index index.html;

location / {
    # First attempt to serve request as file, then as directory, then fall back to displaying the index.html
    try_files $uri $uri/ /index.html;
}
```

4) Create static-files.conf
```text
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


proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_set_header Authorization $http_authorization;
# proxy_set_header X-NginX-Proxy true;
# proxy_max_temp_file_size 0;
# proxy_redirect off;
# proxy_read_timeout 240s;
# TODO: proxy_cache_bypass $http_upgrade;
```

5) Create symbolic links in /etc/nginx/sites-enabled
```sh
ln -s /etc/nginx/sites-available/nean.io /etc/nginx/sites-enabled/nean.io

ln -s /etc/nginx/sites-available/dev.nean.io /etc/nginx/sites-enabled/dev.nean.io
```
# Breakdown:
ln: make link command
-s: symbolic link flag


Property descriptions: http://tjluis.blogspot.com/2014/04/nginx-config-file-with-comment-for.html OR https://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940

Setup multiple apps: https://www.digitalocean.com/community/questions/setting-up-multiple-nodejs-applications-using-nginx-vitual-hosts

Setup pm2: https://medium.com/today-i-learned-chai/setup-node-js-application-with-pm2-and-nginx-72840f44ea73

TODO: check Web Sockets

Proxy learning: https://www.digitalocean.com/community/tutorials/understanding-nginx-http-proxying-load-balancing-buffering-and-caching

## Setup DNS

1) Create Cloudflare account
2) DNS section (Domain name system)
3) Create A record (root domain) eg. nean.io
  * Name = @
  * IPv4 address = 35.225.150.147
4) Create A record (sub domain) eg. dev.nean.io
  * Name = dev
  * IPv4 address = 35.225.150.147

## Setup Nginx with Let's Encrypt SSL (HTTPS certificate)

Source: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04

server SSL: https://support.cloudflare.com/hc/en-us/articles/200170416-What-do-the-SSL-options-Off-Flexible-Full-Full-Strict-mean-

disable http access to server after ssl cert

## Setup Nginx with HTTP/2

Source: https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-with-http-2-support-on-ubuntu-18-04

## Setup Node.js

Source: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-18-04

Extra: https://medium.com/the-node-js-collection/switching-from-cluster-module-to-pm2-rabbitmq-in-node-js-d0cce5eb96f4

Install NVM (Node version manager: https://github.com/creationix/nvm)
```sh
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```

Test NVM
```sh
nvm --version
```

List Node versions
```sh
nvm ls-remote
```

Install Node
```sh
nvm install v10.13.0
```

Test Node
```sh
node --version
```

NPM packages to work (those that require compiling code from source, for example)
```sh
sudo apt install build-essential
```

Notes:
* check how to run multiple versions of Node and test on newer ones

## Setup PM2

Install PM2
```sh
npm install pm2 -g
```

Test PM2
```sh
pm2 -v
```

### Ecosystem File (configuration)

1) Navigate to root of projects
```sh
pm2 init
```

2) Replace ecosystem.config.js text
```javascript
// Options reference: https://pm2.io/doc/en/runtime/reference/ecosystem-file/

const environmentVariables = {
    APP_HOST: '',
    AUTHENTICATION_KEY: '37LvDSm4XvjYOh9Y',
    AMQP_URL: 'amqp://guest:guest@localhost:5672',
    DATABASE_PASSWORD: '***',
    DATABASE_URI: 'bolt://localhost',
    DATABASE_USERNAME: '***',
    NODE_ENV: 'production',
    SENDGRID_API_KEY: '***',
    SENDGRID_TEMPLATE_FEEDBACK: '***',
    SENDGRID_TEMPLATE_FORGOT_PASSWORD: '***',
    SENDGRID_TEMPLATE_INVITE: '***',
    SENDGRID_TEMPLATE_NOTIFICATION: '***',
    SENDGRID_TEMPLATE_PASSWORD_UPDATED: '***',
    SENDGRID_TEMPLATE_PAYMENT_SUCCESSFUL: '***',
    SENDGRID_TEMPLATE_RESEND_EMAIL_VERIFICATION_LINK: '***',
    SENDGRID_TEMPLATE_SYSTEM: '***',
    SENDGRID_TEMPLATE_WELCOME: '***',
    STRIPE_KEY: '***',
    VAPID_PRIVATE_KEY: '***',
    VAPID_PUBLIC_KEY: '***',
};

function generate(environment, server, port = 0, instances = 1) {
    return {
        name: `${environment}_${server}`,
        script: `${server}.bundle.js`,
        cwd: `${environment}/dist/server/${server}`,
        instances: instances,
        env: { ...environmentVariables, PORT: port },
        // Time in ms to wait before restarting a crashing app
        restart_delay: 10000,
        // Number of times a script is restarted when it exits in less than min_uptime
        max_restarts: 10,
        // Minimum uptime of the app to be considered started
        min_uptime: 7000
    }
}

module.exports = {
    apps: [
        generate('prod', 'web', 3010, 2),
        generate('prod', 'worker'),
        generate('dev', 'web', 3020, 2),
        generate('dev', 'worker'),
    ],
    deploy: {
        dev: {
            host: 'localhost',
            ref: 'origin/dev',
            repo: 'https://github.com/heroku/node-js-getting-started.git',
            path: 'var/www/nean.io/deploy/dev',
            'post-deploy': 'npm install && npm run build && pm2 reload ecosystem.config.js'
        },
        staging: {
            host: 'localhost',
            ref: 'origin/staging',
            repo: 'https://github.com/heroku/node-js-getting-started.git',
            path: 'var/www/nean.io/deploy/staging',
            'post-deploy': 'npm install && npm run build && pm2 reload ecosystem.config.js'
        }
    }
};
```

### Detect github commits
https://github.com/adnanh/webhook

### Auto start at boot

1) Generate script to run
```sh
pm2 startup
```

2) Copy paste command to setup

3) Take snapshot of what processes should start on startup
```sh
pm2 save
```

4) Test
```sh
sudo systemctl status pm2-<USERNAME>
```

### Auto start at boot

Link/connect pm2 to web interface
```sh
pm2 link <key> <key> MACHINE_NAME
```

### Setup DEV environment

### Automatic build and deploy if pushed to DEV

Source: https://medium.com/@riyadhalnur/managing-and-deploying-nodejs-apps-with-pm2-173fbc7d3f95

### Setup logs

## Setup Neo4j

1) Install Java
```sh
sudo apt install openjdk-8-jre
```

2) Signing Key
```sh
wget -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -
```

3) Source List File
```sh
echo 'deb https://debian.neo4j.org/repo stable/' | sudo tee -a /etc/apt/sources.list.d/neo4j.list
```

4) Install Neo4j
```sh
sudo apt update

sudo apt-get install neo4j=1:3.4.9
```

5) Test
```sh
sudo service neo4j status
```

6) Start automatically on boot
```sh
sudo systemctl enable neo4j
```

Navigate to localhost:7474 in your browser

### Set different user

1) Enter cypher shell
```sh
/usr/bin/cypher-shell -u neo4j -p neo4j
```

2) Create user and disable password set on first login
```sh
CALL dbms.security.createUser('nean_dev', 'nean_dev', false)
```

### Setup periodic backups

### Neo4j docker containers (Multiple databases/instances)
### Source: https://neo4j.com/docs/operations-manual/current/installation/docker/

1) Get the image
```sh
sudo docker pull neo4j
```

2) Start 1st DB
```sh
sudo docker run -d \
    --publish=7474:7474 \
    --publish=7687:7687 \
    --volume=$HOME/neo4j/nean.io/data:/data \
    --volume=$HOME/neo4j/nean.io/logs:/logs \
    --env=NEO4J_dbms_memory_heap_max__size=512M \
    --env=NEO4J_dbms_memory_pagecache_size=512M \
    --restart=on-failure:10 \
    --user="$(id -u):$(id -g)" \
    --name=nean.io \
    neo4j:3.4
```

3) Start 2nd DB
```sh
sudo docker run -d \
    --publish=7475:7474 \
    --publish=7688:7687 \
    --volume=$HOME/neo4j/dev.nean.io/data:/data \
    --volume=$HOME/neo4j/dev.nean.io/logs:/logs \
    --env=NEO4J_dbms_memory_heap_max__size=512M \
    --env=NEO4J_dbms_memory_pagecache_size=512M \
    --restart=on-failure:10 \
    --user="$(id -u):$(id -g)" \
    --name=dev.nean.io \
    neo4j:3.4
```

#### Breakdown:
* -d: detached mode: Container starts up and run in background. Console is not attached to the container's process.
* --publish: first port is what docker exposes and second one is what it maps to in the container
    * 7474 for Neo4j Browser
    * 7474 for HTTP connection
    * 7473 for HTTPS connection
    * 7687 for Bolt connection
* --volume: shared filesystems
* --env: spesify environment config. 512 MB is the default for both but should be increased in prod.
* --restart=on-failure: Restart only if the container exits with a non-zero exit status. Optionally, limit the number of restart retries the Docker daemon attempts.
* Assign current user to run neo4j with. NB: make sure neo4j folder in $HOME has read/write permission by current user else "sudo chown -R <USERNAME>:<USERNAME> neo4j"
* Unique name for the container
* neo4j: version

## Setup RabbitMQ

1) Signing Key
```sh
wget -O - "https://github.com/rabbitmq/signing-keys/releases/download/2.0/rabbitmq-release-signing-key.asc" | sudo apt-key add -
```

2) Source List File (debian bionic main + erlang)
```sh
echo "deb https://dl.bintray.com/rabbitmq/debian bionic main erlang" | sudo tee /etc/apt/sources.list.d/bintray.rabbitmq.list
```

3) Install packages
```sh
sudo apt update

sudo apt install rabbitmq-server
```

4) Test
```sh
sudo service rabbitmq-server status
```

5) Install management plugin
```sh
sudo rabbitmq-plugins enable rabbitmq_management
```

5) Test

Navigate to localhost:15672 in your browser

### Set different user

## Install Git

Source: https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-18-04

1) Install
```sh
sudo apt install git
```

2) Set global git configuration
```sh
git config --global user.name "Your Name"

git config --global user.email "youremail@domain.com"
```

## Setup Reddis

## Logs retention
* .pm2 folder in $HOME for pm2 logs
* web + worker logs in dist > server
* neo4j logs
* rabbitmq logs
* nginx logs
* vnc logs (.vnc/HOSTNAME:1.log)
* docker logs (/var/lib/docker/containers/<CONTAINER_ID>/<CONTAINER_ID>-json.log)

# Top things to check

Source: https://hashnode.com/post/10-things-you-shouldnt-do-while-running-nodejs-in-production-cisab2fyu0s9oth5341faywcw

Is this needed for nginx to work?
```sh
sudo chown -R www-data:www-data nean.io
```


## Docker

## Setup (docker-compose)
```yml
## $ CURRENT_UID=$(id -u):$(id -g) docker-compose up -d
## db backups: https://stackoverflow.com/questions/45166636/create-neo4j-databse-from-backup-inside-neo4j-docker

version: '3'

services:
  neo4j.dev.nean.io:
    container_name: neo4j.dev.nean.io
    image: graphfoundation/ongdb-enterprise:3.4.9
    ports:
      - "7474:7474"             ## Browser
      - "7687:7687"             ## Bolt connection
    volumes:
      - C:/Users/Best/Desktop/docker-compose/test/neo4j/dev.nean.io/data:/data
      - C:/Users/Best/Desktop/docker-compose/test/neo4j/dev.nean.io/logs:/logs
      - C:/Users/Best/Desktop/docker-compose/test/neo4j/dev.nean.io/backup:/backup
    environment:
      NEO4J_dbms_memory_heap_max__size: "512M"
      NEO4J_dbms_memory_pagecache_size: "512M"
    restart: on-failure

  neo4j.nean.io:
    container_name: neo4j.nean.io
    image: graphfoundation/ongdb-enterprise:3.4.9
    ports:
      - "7475:7474"             ## Browser
      - "7688:7687"             ## Bolt connection
    volumes:
      - C:/Users/Best/Desktop/docker-compose/prod/neo4j/nean.io/data:/data
      - C:/Users/Best/Desktop/docker-compose/prod/neo4j/nean.io/logs:/logs
      - C:/Users/Best/Desktop/docker-compose/prod/neo4j/nean.io/backup:/backup
    environment:
      NEO4J_dbms_memory_heap_max__size: "512M"
      NEO4J_dbms_memory_pagecache_size: "512M"
    restart: on-failure

  rabbitmq.dev.nean.io:
      container_name: rabbitmq.dev.nean.io
      image: rabbitmq:3.7-management
      hostname:  rabbitmq.dev.nean.io
      environment:
        - RABBITMQ_DEFAULT_USER = guest
        - RABBITMQ_DEFAULT_PASS = guest
      ports:
        - "15672:15672"       ## Management Plugin
        - "5672:5672"         ## AMQP connection
      restart: on-failure

  rabbitmq.nean.io:
      container_name: rabbitmq.nean.io
      image: rabbitmq:3.7-management
      hostname:  rabbitmq.nean.io
      environment:
        - RABBITMQ_DEFAULT_USER = guest
        - RABBITMQ_DEFAULT_PASS = guest
      ports:
        - "15673:15672"       ## Management Plugin
        - "5673:5672"         ## AMQP connection
      restart: on-failure

```


### Neo4j Backup
```sh
docker exec neo4j.nean.io bin/neo4j-admin backup --from=localhost:6362 --backup-dir=/backup --name=graph.db-backup --fallback-to-full=true --check-consistency=true --pagecache=2G
```