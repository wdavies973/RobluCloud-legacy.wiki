### Supported Platforms
-Linux (Ubuntu is recommended)  
-Raspberry PI works well
### Ports to forward
* TCP 80
* TCP 8080
* TCP 22
* TCP 1337
* TCP 1337
### Installation
* Use PuTTTY to SSH into your server. If you don't know how to do this, check out a tutorial.
* Clone RobluCloud: ```git clone https://github.com/wdavies973/RobluCloud```
* Enter the following commands:
    * ```ALTER USER ubuntu PASSWORD <your unique password>;```
    * ```cd RobluCloud```
* Install Postgres (database)
    * ```sudo apt-get install postgresql```
    * ```sudo ln -s /usr/bin/nodejs /usr/bin/node```
    * ```sudo su postgres```
    * ```psql```
    * ```create database production_database;```
    * ```\q``` to exit postgres
    * ```exit``` to return to main user
* Install the following Node models:
    * ```sudo chown -R $USER /usr/local/```
    * ```sudo apt-get update```
    * ```sudo apt-get install npm```
    * ```sudo npm -g install sails```
    * ```curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -```
    * ```sudo apt-get install -y nodejs```
    * ```sudo npm install asyncawait --save```
    * ```sudo npm install bcrypt-nodejs --save```
    * ```sudo npm install ejs --save```
* Creating an Admin account on the server
    * ```sudo su postgres```
    * ```psql```
    * ```\connect <database name>```
    * ```INSERT INTO admin (auth) VALUES ('auth-string');```

