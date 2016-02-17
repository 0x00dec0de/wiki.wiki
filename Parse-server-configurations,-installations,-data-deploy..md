## Setup and configure the parse-server (DRAFT) 

Before starting you need have a running clean installation VPS.  
You can make this using the services providers like:  
[vultr.com](http://vultr.com)  
[digitalocean.com](http://digitalocean.com)  
[aws.amazon.com](https://aws.amazon.com)  
etc..   

I use ubuntu 14.04 LTS x64     
You can use any one of a linux distributive, but i'm wrote this instructions for ubuntu. 
IMPORTANT: OS will be x86_64 arch.
   
Ok, so let's start...

#### Setup MongoDB
First action what we do it's installing and configuring MongoDB.   
Go to [MongoDB site](https://docs.mongodb.org/manual/administration/install-on-linux/) and choose linux distributive what you use. 

```
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
apt-get update
apt-get install -y mongodb-org
```
Ok after instalation we will be configure mongo.

WARNING: Don't do that! If you've had not clean installation of mongodb! It's important! You may delete a production data!
 
Before we start working with enysing on this server, we need reset mongodb and set "directoryPerDB: true" parameters. 

```
cat /etc/mongod.conf | grep dbPath
cp -rf /var/lib/mongodb{,_orig}
rm -rf /var/lib/mongodb/* 
service mongod start
mongo
```
Mongodb shell
```
rs.initiate()
```

After login to mongo console you see:
``
mongo
``
 Output example: 
```
For interactive help, type "help".
For more comprehensive documentation, see
	http://docs.mongodb.org/
Questions? Try the support group
	http://groups.google.com/group/mongodb-user
Server has startup warnings: 
2016-02-08T11:06:52.868+0000 I CONTROL  [initandlisten] 
2016-02-08T11:06:52.868+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-02-08T11:06:52.868+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-02-08T11:06:52.868+0000 I CONTROL  [initandlisten] 
2016-02-08T11:06:52.868+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-02-08T11:06:52.868+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-02-08T11:06:52.868+0000 I CONTROL  [initandlisten]
```

But before edit ``/etc/init/mongod.conf``, we need set up authentication credentials for the database connections.   
Open mongodb shell on you server:  

```
mongo
```
Select database: 
```
use admin
```
And run following query, where change "USER" and "PASSWORD" on your own.  
```
db.createUser(
  {
    user: 'USER',
    pwd: 'PASSWORD',
    roles: [ { role: 'userAdminAnyDatabase', db: 'admin' } ]
  }
)

```
Fix the warnings. 
```
cp /etc/init/mongod.conf{,.bk}
vim /etc/init/mongod.conf
```
Diff ``  diff -U 2 /etc/init/mongod.conf.bk /etc/init/mongod.conf ``
```
--- /etc/init/mongod.conf.bk	2016-02-08 12:04:36.975788826 +0000
+++ /etc/init/mongod.conf	2016-02-08 12:07:24.995819651 +0000
@@ -23,4 +23,10 @@
   touch /var/run/mongodb.pid
   chown $DAEMONUSER /var/run/mongodb.pid
+ if test -f /sys/kernel/mm/transparent_hugepage/enabled; then
+   echo never > /sys/kernel/mm/transparent_hugepage/enabled
+ fi
+ if test -f /sys/kernel/mm/transparent_hugepage/defrag; then
+   echo never > /sys/kernel/mm/transparent_hugepage/defrag
+ fi
 end script

```
Now  restart service `` service mongod restart `` and test login with mongo shell `` mongo``   
Now you don't see any warnings  

Ok, so now we need enable auth and set failIndexKeyTooLong as false it's requirements for parse-server.
```
vim /etc/mongod.conf
```
Diff of all changelog
```
--- /etc/mongod.conf.bk	2016-02-08 12:28:29.103693635 +0000
+++ /etc/mongod.conf	2016-02-08 12:56:32.769225563 +0000
@@ -6,6 +6,7 @@
 # Where and how to store data.
 storage:
   dbPath: /var/lib/mongodb
+  directoryPerDB: true
   journal:
     enabled: true
 #  engine:
@@ -15,6 +16,7 @@
 # where to write logging data.
 systemLog:
   destination: file
+  timeStampFormat: iso8601-utc
   logAppend: true
   path: /var/log/mongodb/mongod.log
 
@@ -26,7 +28,8 @@
 
 #processManagement:
 
-#security:
+security:
+  authorization: enabled
 #operationProfiling:
 
 #replication:
@@ -38,3 +41,7 @@
 #auditLog:
 
 #snmp:
+
+setParameter:
+  failIndexKeyTooLong: false
+

```
Now restart mongodb and check settings 

```
service mongod restart 
mongo
```
Example: 
```
> use admin
> db.auth("USER","PASSWORD")
1
> db.getSiblingDB('admin').runCommand( { getParameter: 1, failIndexKeyTooLong: false } )
{ "failIndexKeyTooLong" : false, "ok" : 1 }
```
#### Setup Node.js 

```
apt-get install -y build-essential
apt-get install libkrb5-dev
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.2/install.sh | bash
 
# Restart your terminal or run
source ~/.profile
  
# Install the NodeJS version needed
nvm install 4.1
 
# Select the right version
nvm use 4.1
  
# update npm
npm install npm -g

``` 
Now we need create new project.
```
mkdir localParseServer
cd localParseServer 
npm init
```
``cat package.json`` 
```
{
  "name": "local_parse_server",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express": "~4.2.x",
    "kerberos": "~0.0.x",
    "parse": "~1.6.12",
    "parse-server": "~2.0"
  }
}
```

and run ``npm install``

Create index file 
``touch index.js ``

```
var express = require('express');
var ParseServer = require('parse-server').ParseServer;

var app = express();
var api = new ParseServer({
  databaseURI: 'mongodb://your.mongo.uri',
  cloud: './cloud/main.js',
  appId: 'myAppId',
  fileKey: 'myFileKey',
  masterKey: 'mySecretMasterKey',
  clientKey: 'myClientKey',
  restAPIKey: 'myRESTAPIKey',
  javascriptKey: 'myJavascriptKey',
  dotNetKey: 'myDotNetKey',
});

// Serve the Parse API at /parse URL prefix
app.use('/parse', api);

var port = 1337;
app.listen(port, function() {
  console.log('parse-server-example running on port ' + port + '.');
});
```
Change the next settings: 
```
var api = new ParseServer({
  
  // Connection string URI for your MongoDB.
  databaseURI: 'mongodb://USERNAME:PASSWORD@HOST:PORT/DATABASE_NAME',
  
  // Path to your app’s Cloud Code
  cloud: './cloud/main.js',
  
  // A unique identifier for your app.
  appId: 'myAppId',
  
  // A key that specifies a prefix used for file storage. (only necessary for old files in s3 clarify this)
  fileKey: 'myFileKey',
  
  // A key that overrides all permissions. Keep this secret.
  masterKey: 'mySecretMasterKey',
  
  // The client key for your app.
  clientKey: 'myClientKey',
  
  // The REST API key for your app.
  restAPIKey: 'myRESTAPIKey',
  
   // The JavaScript key for your app.
  javascriptKey: 'myJavascriptKey',
  
  // The .NET key for your app.
  //dotNetKey: 'myDotNetKey',
});
```
 


