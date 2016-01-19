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

Installation:

```
git clone git@github.com:code-mancers/chatops_deployer.git
cd chatops_deployer
pwd
# => /root/chatops_deployer
bundle install
```

Open `./exe/chatops_deployer.supervisor` and change the environment variables
in the file to suit your needs.

Create the following supervisor config at `/etc/supervisor/conf.d/chatops_deployer.conf`:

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
