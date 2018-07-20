If you are interested to deploy private instance of VICINITY Neighbourhood Manager please follow the following guideline.
In case you just want to make use of the platform please proceed to the next section of the wiki.

### Linux machine. Tested in Debian Jessie and Ubuntu

## Pre-requisites

* [GIT](https://git-scm.com/)
* [NodeJS](http://nodejs.org/)

## Get the web application
#### Create and navigate to the folder where the repository should be cloned:
 * mkdir /var/www
 * cd /var/www
#### Clone the repository and rename the folder:
 * git clone https://jalmela@bitbucket.org/bavenir/vicinity.git
 * mv /var/www/vicinity-neighbourhood-manager /var/www/vicinity
#### Point the webApp to the API URL:
* cd /var/www/vicinity/vicinityManager/client/app
* sudo vim env.js
* Comment all the lines except the first
* Add at the bottom: this.env.apiUrl = "http://<IP>:<PORT>"

## Install and configure Mongo DB
#### Install
###### Import they key for the official MongoDB repository.
 * sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
###### After successfully importing the key, you will see:

```
Output
gpg: Total number processed: 1
gpg:               imported: 1  (RSA: 1)
```  
###### Next, we have to add the MongoDB repository details so apt will know where to download the packages from. Issue the following command to create a list file for MongoDB.
* WARNING: It may change depending on the Linux distribution
* echo "deb http://repo.mongodb.org/apt/debian jessie/mongodb-org/3.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
###### After adding the repository details, update the packages list and install the MongoDB package.
* sudo apt-get update
* sudo apt-get install -y mongodb-org
###### Once MongoDB installs, start the service, and ensure it starts when your server reboots:
* sudo systemctl enable mongod.service
* sudo systemctl start mongod
* sudo systemctl status mongod – Check it runs properly

#### VERY IMPORTANT
###### Create target folders for mongo and give permissions to the mongo user on that folders.   
* Mkdir /data/db
* Chown -R mongodb:mongodb /data/db
* Chown -R mongodb:mongodb /var/lib/mongodb
#### Configuration file -- /etc/mongod.conf
###### Set paths to:
* Storage --> dbPath: /data/db
* SystemLog --> path: /var/log/mongodb/mongod.log

## Run the client
#### Install Angular Web App
* sudo npm install -g bower
* cd /var/www/vicinity/vicinityManager/client
* sudo bower install --allow-root
* sudo npm install
#### Install NGINX -- https://www.nginx.com/resources/wiki/start/
* sudo apt-get update
* sudo apt-get upgrade
* sudo apt-get install nginx
#### Configure NGINX
* https://www.linode.com/docs/web-servers/nginx/how-to-configure-nginx
#### Backup the old configuration
* cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup
* sudo service nginx reload
#### Create server files and paste the script below
* sudo touch /etc/nginx/sites-available/vicinity
* sudo touch /etc/nginx/sites-enabled/vicinity
#### Script vicinity

```
server {
listen 80 default_server;
listen [::]:80 default_server;

root /var/www/vicinity/vicinityManager/client/app;

# Add index.php to the list if you are using PHP
index index.html index.htm index.nginx-debian.html;

server_name _;

location / {
# First attempt to serve request as file, then
# as directory, then fall back to displaying a 404.
try_files $uri $uri/ =404;
}
}

```
#### Run the service
* sudo rm /etc/nginx/sites-enabled/default
* sudo service nginx restart

## Run the server
#### Install Node JS app
* cd /var/www/vicinity/vicinityManager/server
* sudo npm install

#### Install forever
* npm install –g forever
* sudo mkdir /var/run/forever

#### Create a service
* sudo touch /etc/init.d/vcnt_server
* sudo chmod a+x /etc/init.d/ vcnt_server
* sudo update-rc.d vcnt_server defaults

#### Script
* Update environmental variables within the script below. Use the corrensponding information for your deployment.

```
#!/bin/bash
### BEGIN INIT INFO
# If you wish the Daemon to be lauched at boot / stopped at shutdown :
#
#    On Debian-based distributions:
#      INSTALL : update-rc.d scriptname defaults
#      (UNINSTALL : update-rc.d -f  scriptname remove)
#
#    On RedHat-based distributions (CentOS, OpenSUSE...):
#      INSTALL : chkconfig --level 35 scriptname on
#      (UNINSTALL : chkconfig --level 35 scriptname off)
#
# chkconfig:         2345 90 60
# Provides:          /var/www/vicinity/vicinityManager/server/bin/www
# Required-Start:    $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: forever running /var/www/vicinity/vicinityManager/server/bin/www
# Description:       /var/www/vicinity/vicinityManager/server/bin/www
### END INIT INFO
#
# initd a node app
# Based on a script posted by https://gist.github.com/jinze at https://gist.github.com/3748766
#

if [ -e /lib/lsb/init-functions ]; then
	# LSB source function library.
	. /lib/lsb/init-functions
fi;

pidFile="/var/log/vicinity/vcnt_server.pid"
logFile="/var/log/vicinity/vcnt_server.log"
outFile="/var/log/vicinity/vcnt_server.out"
errFile="/var/log/vicinity/vcnt_server.err"
command="node"
nodeApp="/var/www/vicinity/vicinityManager/server/bin/www"
foreverApp="forever"


### EXPORT environmental variables
# PORT
export PORT=3000
# MONGO DB URL
export VCNT_MNGR_DB=<YOUR MONGO CONNECTION STRING>
# Comm Server URL and token
export commServerToken=<YOUR COMM SERVER ACCESS TOKEN>
export commServerUrl=<YOUR COMM SERVER URL>
# JWT Token secret
export jwtTokenSecret=<YOUR JWT SECRET>
# Semantic Repository URL
export semanticRepoUrl=<YOUR SEMANTIC REPOSITORY URL>
# SMTP configuration
export smtpHost=<SMTP SERVER HOST>
export smtpUser=<SMTP SERVER USER>
export smtpPassword=<SMTP SERVER PASSWORD>
export mailServer=<NO REPLY MAIL>

start() {
   echo "Starting $nodeApp"

   # Notice that we change the PATH because on reboot
   # the PATH does not include the path to node.
   # Launching forever with a full path
   # does not work unless we set the PATH.
   PATH=/usr/local/bin:$PATH
	export NODE_ENV=production
   PORT=$PORT VCNT_MNGR_DB=$VCNT_MNGR_DB $foreverApp start --pidFile $pidFile -l $logFile -o $outFile -e $errFile -a -d -c "$command" $nodeApp
   RETVAL=$?
}

restart() {
	echo -n "Restarting $nodeApp"
	$foreverApp restart $nodeApp
	RETVAL=$?
}

stop() {
	echo -n "Shutting down $nodeApp"
   $foreverApp stop $nodeApp
   RETVAL=$?
}

status() {
   echo -n "Status $nodeApp"
   $foreverApp list
   RETVAL=$?
}

case "$1" in
   start)
        start
        ;;
    stop)
        stop
        ;;
   status)
        status
       ;;
   restart)
   	restart
        ;;
	*)
       echo "Usage:  {start|stop|status|restart}"
       exit 1
        ;;
esac
exit $RETVAL
```

#### Run service
* sudo mkdir /var/log/vicinity
* sudo touch /var/log/vicinity/vcnt_server.out
* sudo touch /var/log/vicinity/vcnt_server.log
* sudo touch /var/log/vicinity/vcnt_server.pid
* sudo touch /var/log/vicinity/vcnt_server.err
* sudo service vcnt_server start

## Putting all together -- First user and organisation in the app
#### To start using the web app we need to create the first user manually
###### Basic set up
* Create dB vicinity_neighbourhood_manager in Mongo
* Create the collections user and useraccounts
###### Insert first organisation in Mongo – In the useraccount collection

```
db. useraccounts.insert({
    "name" : "admin",
    "cid" : "admin",
    "businessId" : "00000000",
    "skinColor" : "black",
    "location" : "test",
    "status" : "active"
})
```
###### Find organisation and copy the Mongo Id
* db.useraccounts.find({organisation: organisationName}).pretty()
###### Insert first user – In the user collection

```
  db.users.insert({
    "email" : "admin@admin.com",
    "occupation" : "admin",
    "name" : "admin",
    "location" : "test",
    "authentication" : {
        "hash" : REQUEST FIRST PASSWORD TO BAVENIR,
        "principalRoles" : [
            "user",
            "devOps",
            "administrator"
        ]
    },
    "accessLevel" : 1,
    "cid" : {
        "id" : < organisation MongoId >,
        "extid" : "admin"
    },
    "status" : "active"
}
  })
```

###### Add your new user to the organisation
* db.useraccounts.update({'organisation': organisationName},{'accountOf': { $push:{'id': < user MongoId >, 'extid': "admin@admin.com" }}})
###### Try to log in
* Navigate your browser to the app domain and use the mail and password to do the first log in.

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Build-the-platform">⬆️</a></div>