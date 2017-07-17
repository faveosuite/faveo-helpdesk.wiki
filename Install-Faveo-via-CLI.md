## Step 1 
The initial command to install faveo using CLI
`php artisan install:faveo `

**PS:** In pro installation you will need serial key and order number but in community this is not required

It shows your current php environment with loaded extensions


## Step 2
Once faveo has completed the initial checking, you can run command for Migrating and seeding database. 
`php artisan install:db` 

On screen you can see migrations table created success message and seeded tables success message.

* On installation admin user will be created, id & password is displayed on screen. 
* Finally you should give your portal URL (with www/non www and/or http/https ). You can change these setting later from Admin Panel >> Settings >> System setting
* For security reason you should change the password after installation. 