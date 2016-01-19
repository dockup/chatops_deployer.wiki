## Accessing the server

Once your public key is added to the server's authorized_keys list, you can add the following to your `~/.ssh/config)` and connect to the server using `ssh devops`.
Install mosh and open 60000 - 6000x (UDP) ports depending on number of concurrent mosh connections you may need (If you want to use mosh that is).

```
Host devops
    HostName 46.4.126.75
    User root
```

## Server setup

This guide assumes you are root user.

### 1. ~/.netrc
Add the following entry to `~/.netrc` (create the file if it doesn't exist):

```
machine github.com login <github bot's oauth token> password
```

Replace <github bot's oauth token> with the oauth token of your github bot user.
You'll be adding this bot to those Github projects which need chatops deployment.

This allows chatops_deployer to clone private github repos.

### 2. ~/.ssh/config
Add the following entry to `~/.ssh/config` (create the file if it doesn't exist):

```
Host github.com
    StrictHostKeyChecking no
```

This disables the prompt that appears when cloning repositories asking to add github.com to known_hosts.

### 3. Install supervisor
```
apt-get install supervisor
# Make sure it's running:
service supervisor restart
```

### 4. Ruby
Install RVM and latest Ruby (2.2 at time of writing).

### 5. /etc/hosts
Add the following to the /etc/hosts file:

```
127.0.0.1 <your_organization_name>.dockerhub
```

We'll use this later as the alias for your private docker registry

### 6. Increase OS level async IO limit

This increases the maximum number of concurrent asynchronous IO requests
that the OS can handle. I've noticed that this easily gets depleted when running
multiple MySQL servers containers

```
sysctl -w fs.aio-max-nr=200000
```

## Services running on the server

These are the long running processes on this server that are needed for chatops:

### 1. chatops_deployer

chatops_deployer is responsible for receiving requests for deploying any branch of any github repository and deploying the app using docker containers.
Follow the [chatops_deployer wiki](https://github.com/code-mancers/chatops_deployer/blob/master/doc/project_setup.md)
to learn how to setup chatops deployment for your projects.

Installation:

Prerequisites : Install `nginx` (`apt-get install nginx`) and
`docker-compose` ([instructions](https://github.com/docker/compose/releases/tag/1.5.2))

```
git clone https://github.com/code-mancers/chatops_deployer.git
cd chatops_deployer
pwd
# => /root/chatops_deployer
bundle install
```

Some notes for maintainers:
* Location: `/root/chatops_deployer` (or wherever you want to install it)
* Maintained source: https://github.com/code-mancers/chatops_deployer
* Exposed port: 8000
* Start/stop/restart: `supervisorctl <start/stop/restart> chatops_deployer`

Upgrading:

```
cd /root/chatops_deployer
git pull
# Add any new environment variable to ./exe/chatops_deployer.supervisor if needed
supervisorctl restart chatops_deployer
```

If there are any configuration changes needed in projects after the upgrade, don't forget to make
those changes in your projects.

#### Managing with supervisor:

Open `./exe/chatops_deployer.supervisor` and change the environment variables
in the file to suit your needs. Follow the [chatops_deployer README](https://github.com/code-mancers/chatops_deployer#usage)
if you get stuck.

Now add a supervisor config to manage chatops_deployer. For this, create a file at
`/etc/supervisor/conf.d/chatops_deployer.conf` with the following content:

```
[program:chatops_deployer]
command=/usr/local/rvm/wrappers/default/ruby /root/chatops_deployer/exe/chatops_deployer.supervisor
directory=/root/chatops_deployer
user=root
autostart=true
autorestart=true
startretries=3
stdout_logfile=/root/chatops_deployer/out.log
stdout_logfile_maxbytes=1MB
stdout_logfile_backups=10
redirect_stderr=true
stopsignal=TERM
environment=HOME='/root',USER='root'
```

Run the following to start the process:
```
# Reads the new config
supervisorctl reread
# Start the process
supervisorctl start chatops_deployer
```

### 2. docker_auto_build

This service listens to requests for building docker images, then clones the
github repository, builds the docker image for the source code using a
Dockerfile and pushes the docker image to a private docker registry.

Installation:

```
git clone https://github.com/code-mancers/docker_auto_build.git
cd docker_auto_build
pwd
# => /root/docker_auto_build
bundle install
```

Notes for maintainers:

* Location: `/root/docker_auto_build`
* Maintained source: https://github.com/code-mancers/docker_auto_build
* Exposed port: 8001
* Start/stop/restart: `supervisorctl <start/stop/restart> docker_auto_build`

Upgrading:

```
cd /root/docker_auto_build
git pull
# Add any new environment variable to ./exe/docker_auto_build.supervisor if needed
supervisorctl restart docker_auto_build
```

#### Managing with supervisor:

Open `./exe/docker_auto_build.supervisor` and change the environment variables
in the file to suit your needs. Follow the [docker_auto_build README](https://github.com/code-mancers/docker_auto_build)
if you get stuck.

Now add a supervisor config to manage docker_auto_build. For this, create a file at
`/etc/supervisor/conf.d/docker_auto_build.conf` with the following content:

```
[program:docker_auto_build]
command=/usr/local/rvm/wrappers/default/ruby /root/docker_auto_build/exe/docker_auto_build.supervisor
directory=/root/docker_auto_build
user=root
autostart=true
autorestart=true
startretries=3
stdout_logfile=/root/docker_auto_build/out.log
stdout_logfile_maxbytes=1MB
stdout_logfile_backups=10
redirect_stderr=true
stopsignal=TERM
environment=HOME='/root',USER='root'
```

Run the following to start the process:
```
# Reads the new config
supervisorctl reread
# Start the process
supervisorctl start docker_auto_build
```

### 3. Hubot

Hubot agent is the user in your chatroom that you can interact with to trigger chatops commands.

Prerequisites:

Create an ubuntu user named `hubot` and install node v0.12.7 using nvm.

* Ubuntu user: hubot
* Location: `/home/hubot/<botname>`
* Maintained source: Wherever you have your hubot source checked in
* Exposed port: 8080
* Start/stop/restart: `supervisorctl <start/stop/restart> codemancers-hubot`

#### Managing with supervisor:

First, create an executable file at ./bin/hubot.supervisor with the following content:

```ruby
#!/bin/sh

set -e

# Add node to PATH
export PATH="/home/hubot/.nvm/versions/node/v0.12.7/bin:$PATH"
# Add hubot to PATH
export PATH="node_modules/.bin:node_modules/hubot/node_modules/.bin:$PATH"

# Add ENV variables for Slack or Hipchat
export HUBOT_HIPCHAT_JID=<bot's hipchat token>
export HUBOT_HIPCHAT_PASSWORD=<bot's hipchat password>
export HUBOT_HIPCHAT_JOIN_PUBLIC_ROOMS=false

# Port where hubot listens for connections
export PORT=8080

# Where chatops_deployer is running.
export DEPLOYER_URL=http://127.0.0.1:8000
# URL where hubot will be accessible
export HUBOT_URL=http://127.0.0.1:8080

exec node_modules/.bin/hubot --name "fred" -a hipchat
```

Now add a supervisor config to manage the process. For this, create a file at
`/etc/supervisor/conf.d/<botname>.conf` with the following content:

```
[program:<botname>]
command=/home/hubot/<botname>/bin/hubot.supervisor
directory=/home/hubot/<botname>
user=hubot
autostart=true
autorestart=true
startretries=3
stdout_logfile=/home/hubot/<botname>/out.log
stdout_logfile_maxbytes=1MB
stdout_logfile_backups=10
stderr_logfile=/home/hubot/<botname>/error.log
stderr_logfile_maxbytes=1MB
stderr_logfile_backups=10
stopsignal=TERM
environment=HOME='/home/hubot',USER='hubot'
```

Run the following to start the process:
```
# Reads the new config
supervisorctl reread
# Start the process
supervisorctl start <botname>
```

### 4. Private docker registry

This private docker registry holds all the images that are used in our playground deployments.
These images are either pushed manually or pushed by docker_auto_build.

#### Setup

Create a directory named `docker-registry` and create a `docker-compose.yml`
file inside it with the following contents:

```yaml
registry:
  image: registry:2
  restart: always
  ports:
    - 5000:5000
  environment:
    REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
    REGISTRY_HTTP_TLS_KEY: /certs/domain.key
    REGISTRY_AUTH: htpasswd
    REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
    REGISTRY_AUTH_HTPASSWD_REALM: Registry Realm
  volumes:
    - ./data:/var/lib/registry
    - ./certs:/certs
    - ./auth:/auth
```

This expects 3 directories relative to `docker-compose.yml`:

1. `data` - An empty directory which will be used as a volume where docker images will be stored
2. `certs` - Where you will generate and store your SSL certificate(`domain.crt`) and key(`domain.key`). [Instructions to generate](https://github.com/docker/distribution/blob/master/docs/insecure.md)
3. `auth` - Where you will generate a file named `htpasswd` which holds docker login credentials. [Instructions to generate](https://github.com/docker/distribution/blob/1c5f8166e4ea5e97251a9d539acbd52f40955756/docs/deploying.md#native-basic-auth)

Note: Make sure that the SSL certificates are generated for the domain `<your_organization_name>.dockerhub`.

Notes for maintainers:

* Location: `/root/registry`
* Exposed port: 5000
* Start: `docker-compose up -d`
* Stop: `docker-compose stop`

### 5. Frontail

Frontail tails the log of chatops_deployer and exposes it to browsers.
It requires node which is available under `hubot` user, so switch to `hubot`
user before installing.


#### Installation

    npm install -g frontail

#### Usage

    frontail /var/log/chatops_deployer.log


Notes for maintainers:

Exposed port: 9001

## Pushing new docker images to private docker registry

Example: you want to add a base image of node v4.2.4.

Steps:

```bash
# Log into devops server
mosh devops

# Pull node:4.2.4 docker image
docker pull node:4.2.4

# Tag this image
docker tag node:4.2.4 <your_organization_name>.dockerhub:5000/node:4.2.4

# Push the tag to local docker registry
docker push <your_organization_name>.dockerhub:5000/node:4.2.4
```

Now you can use `<your_organization_name>.dockerhub:5000/node:4.2.4` as base image in Dockerfiles
used in chatops_deployer.