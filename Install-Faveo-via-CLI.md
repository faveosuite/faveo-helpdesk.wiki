These instructions will work only after server has been configured. If you have not yet configured the server please read the instructions here [Server requirement](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Server-Requirements).

Upload unzipped Faveo files to web server( Apache WWW folder) and follow instructions below

## Step 1 
The initial command to install faveo using CLI is
`php artisan install:faveo `

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/1.jpg)

It shows your current php environment with loaded extensions

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/2.jpg)

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/3.jpg)

In pro installation you will need serial key and order number but in community this is not required

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/3.jpg)

Fill in the database details

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/4.jpg)

## Step 2
Once faveo has completed the initial checking, you can run command for Migrating and seeding database. 
`php artisan install:db` 

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/5.jpg)

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/6.jpg)

On screen you can see migrations table created success message and seeded tables success message.

![CLI Install](http://www.faveohelpdesk.com/user-manual/images/cli-install/7.jpg)

* On installation admin user will be created, id & password is displayed on screen. 
* Finally you should give your Helpdesk URL e.g https://www.faveohelpdesk.com/support (with www/non www and/or http/https ). You can change these setting later from Admin Panel >> Settings >> System setting Please be careful with this and give correct URL, else Faveo will not work post installation.
* For security reason you should change the password after installation. 