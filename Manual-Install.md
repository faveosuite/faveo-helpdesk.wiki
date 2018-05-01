> This installation will work only on Community edition

For some reason if installation GUI wizard or CLI install doesn’t work for you, worry not there is a manual way to install Faveo.

These instructions will work only after server has been configured. If you have not yet configured the server please read the instructions here [Server requirement](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Server-Requirements)

**Step1: Upload files**

At this point you should have downloaded latest version of Faveo. Uncompress the files and upload files and directories in upload folder to a directory of your choice on your server. For example /faveo/, /helpdesk/ or /support/ depending on your preference. Basic knowledge of using FTP is a plus at this stage. If you don't know how to use FTP, we would recommend you read the documentation supplied with your FTP client and learn the basics of uploading and setting permissions on files. 

**Step2: Import database**

Depending on your host you can login to your web hosting control panel or server, create database, user & password and import the sql dump file here. SQL dump file is stored in following location DB/demodatabase.sql

**Step3: Connection string change**

Go to the root folder and look for example.env file. Rename example.env to .env in the root folder. If there is no example.env file then create one .env file.
Update the database connection details here. Default admin user name & Password to access Faveo will be

* Username: demo_admin
* Password: demopass

Congratulations! Faveo is installed and operational! Go to browser and open Faveo URL to login.

**To use Faveo following configuration needs to be done post install**
- Set [Cron](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Cron-Job-or-any-Job-scheduler) URL
- Configure [email](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Attaching-an-email-address-with-Faveo)