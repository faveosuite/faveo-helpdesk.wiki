The Faveo has a few system requirements.

* PHP >= 5.6
* OpenSSL PHP Extension
* PDO PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* Disable asp tags in php
These are the major extension we have listed which are usually not enabled or disabled on the server, there might be many other extension or commonly used extension which we have not listed.

**Web Server:**

* You can use any web server that supports PHP
* Make sure pretty url or search engine friendly url are enabled in the web server. In Apache it's called Mod Rewrite module on different web server this module can have different names

**Database:**

Faveo has been tested only with MySQL database. Though Laravel supports 4 different database engines

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.You will need one MySQL database with valid user, password and hostname handy during installation. MySQL user must have FULL privileges on the database. If you are unsure whether you have these details or if the user has sufficient permissions, please consult your host or database admin before proceeding.

**Faveo Probe:**

Use Faveo probe to test if your server is suitable to install/run Faveo

**Link:** https://github.com/ladybirdweb/faveo-probe

**PS:** Faveo probe cannot test if pretty url or search engine friendly url's are enabled on your server