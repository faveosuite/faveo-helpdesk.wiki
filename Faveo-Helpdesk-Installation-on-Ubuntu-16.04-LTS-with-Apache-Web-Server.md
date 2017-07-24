# Introduction

This document will list on how to install Faveo Help Desk on a new Ubuntu server.

We will install following dependencies in order to make Faveo Helpdesk work
- Apache
- PHP 5.6
- PHP Extensions 
- MySQL
- Composer
- Cron Job

## IP Tables Configuration

`iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

`iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 80 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

`iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 443 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

## Create a user for Faveo and Add Repos

`useradd -r www-data && usermod -G www-data www-data`

`apt-add-repository -y ppa:ondrej/php &&  apt-get update`

`apt-add-repository -y ppa:git-core/ppa && apt-get update`

`apt-get update && apt-get -y install software-properties-common python-software-properties`

## Install MySQL Server and Configure a Database for Faveo
 
`apt-get -y install mysql-server mysql-client`

`service mysql start`

`mysql_secure_installation`

`mysql -u root -p`

`CREATE DATABASE faveo;`

`GRANT ALL PRIVILEGES ON faveo.* TO 'faveouser'@'localhost' IDENTIFIED BY 'faveouserpass';`

`FLUSH PRIVILEGES;`

`quit`

## Install Common Packages and PHP with Extensions

In this step we install following
- PHP
- Required PHP Extension
- MariaDB
- Git
- Curl
- OpenSSL

`apt-get -y install php5.6-bz2 php5.6-cli php5.6-curl php5.6-json php5.6-mbstring php5.6-mcrypt php5.6-mysql php5.6-readline php5.6-sqlite3 php5.6-xml php5.6-xsl php5.6-zip php5.6-fpm php5.6-common php-xdebug apache2 libapache2-mod-php5.6 php5.6-imap git curl`

`a2enmod rewrite`

`a2enmod proxy_fcgi setenvif`


## Copy Faveo Help Desk from Github

Create a folder for Faveo and clone Faveo Help Desk Community latest release from Github to it

`mkdir -p /var/www/html/faveo`

`git clone https://github.com/ladybirdweb/faveo-helpdesk.git /var/www/html/faveo/`

`chown www-data:www-data /var/www -R`

`chmod -R 755  /var/www/html/faveo`

`chmod -R 755  /opt/faveo/faveo-helpdesk/storage`

`chmod -R 755  /opt/faveo/faveo-helpdesk/bootstrap`

`rm /var/www/html/faveo/example.env`


## Copy Faveo Help Desk via SSH

Incase you want to upload the Faveo files from your local system to your server and not use Github, then follow this step

`scp username@source:/location/to/file username@destination:/where/to/put`
 
## Install Composer

Change the directory to faveo folder

`cd /var/www/html/faveo`

`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`

`php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`

`php composer-setup.php --install-dir=/usr/local/bin --filename=composer`

`php -r "unlink('composer-setup.php');"`

## Create a Virtual Host Configuration

`vim /etc/apache2/sites-available/faveo.conf`

Copy the contents below to above file

**<VirtualHost *:80>**

    **ServerName localhost**

    **ServerAdmin webmaster@localhost**

    **DocumentRoot /var/www/html/faveo/public**

    **<Directory /var/www/html/faveo>**

        **AllowOverride All**

    **</Directory>**

    **ErrorLog ${APACHE_LOG_DIR}/error.log**

    **CustomLog ${APACHE_LOG_DIR}/access.log combined**

**</VirtualHost>**

`a2ensite faveo.conf`

`a2dissite 000-default.conf`

`service apache2 restart`

`service php5.6-fpm restart`

`service mysql restart`
 
## Setup Cron Job

We are using default localhost URL where Faveo is installed, you can change the URL based on your system setting and IP address

`crontab -e`

`* * * * * /usr/bin/php /var/www/html/faveo/artisan schedule:run >> /dev/null 2>&1`
 
## Start Installation

Open Faveo Helpdesk URL in the browser and follow the installation wizard