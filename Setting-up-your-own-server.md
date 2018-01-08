Roblu Cloud is designed for deployment on a Linux server. Throw up a virtual box or a PC with Linux of some variety installed. The recommended is Ubuntu. The official server is hosted on AWS.

# Installing dependencies and setting up Sails
1. Open a terminal
2. Enter the following commands:
    1. ```sudo npm install sails```
    2. ```sudo npm install grunt```
    3. ```sails new [server-name]```
    4. ```git clone https://github.com/wdavies973/RobluCloud.git```
3. Install the following npm packages using ```sudo npm install <package> --save```
    * ```ejs```
    * ```async```
    * ```asyncawait```
    * ```async-handler```
    * ```bcrypt-nodejs```
4. Create Postgresql Database (should already be installed)
    1. ```sudo npm install sails-postgresql --save```
    2. ```sudo service postgresql start```
    3. ```psql```
    4. ```create database [database-name]```
    5. ```ALTER USER ubuntu PASSWWORD "password"```
# Making modifications to your server with git
It's recommended to setup the server code in Visual Studio or on Cloud9 and push to git and pull onto the server whenever you want to make changes.
# Enable ports
Enable TCP port 1337 from everywhere, you may also have to add this with ```IPTABLES via sudo iptables -A INPUT -p tcp --dport [PORT] -j ACCEPT```
# Launching your server
* cd into your server directory
* start your app with ```sudo pm2 start app.js -x -- --prod``` (you may have to install pm2)
* stop your app with ```sudo pm2 kill```
* Backup the database with ```pg_dump rc > database.sql```
* For specific AWS setup instructions, follow this Google Doc: https://docs.google.com/document/d/1dyc_TJjWqcFLCQi1lQJPa6luvd9N3c_z1u4HgrYGC5g/edit