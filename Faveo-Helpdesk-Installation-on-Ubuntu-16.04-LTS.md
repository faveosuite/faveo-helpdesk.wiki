# Introduction

This document will list on how to install Faveo Help Desk on a new Ubuntu server.

We will install following dependencies in order to make Faveo Help Desk work
- Apache/NGINX
- PHP 5.6
- PHP Extensions: 
- MySQL/MariaDB
- Composer
- Cron Job

## Please note that you have make changes in the iptables configurations

`iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

`iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 80 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

`iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 443 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

## Create a user for Faveo and update all the repos

`useradd -r www-data && usermod -G www-data www-data`

`wget -O /tmp/nginx-gpg.key http://nginx.org/keys/nginx_signing.key && apt-key add /tmp/nginx-gpg.key`

`  wget -O /etc/apt/sources.list.d/Nginx-stable.list http://ladybirdweb.com/support/uploads/ubuntu16.04/nginx-stable-repo.txt   `

`wget -O /tmp/ondrej-ppa-gpg.key http://ladybirdweb.com/support/uploads/ubuntu16.04/ppa_ondrej-php-gpg-key.txt && apt-key add /tmp/ondrej-ppa-gpg.key `

` wget -O /etc/apt/sources.list.d/ondrej-php-trusty.list http://ladybirdweb.com/support/uploads/ubuntu16.04/ppa_ondrej-php-repo.txt`

` wget -O /tmp/mariadb-gpg.key http://ladybirdweb.com/support/uploads/ubuntu16.04/mariadb-gpg-key.txt && apt-key add /tmp/mariadb-gpg.key`

`  wget -O /etc/apt/sources.list.d/MariaDB101.list http://ladybirdweb.com/support/uploads/ubuntu16.04/mariadb101-repo.txt`

` apt-get update && apt-get upgrade -y`

## Install Common Packages and PHP with Extensions

In this step we install following
- PHP
- Required PHP Extension
- MariaDB
- Git
-Curl
- OpenSSL
 
`apt-get install curl software-properties-common git sl mlocate dos2unix bash-completion openssl mariadb-server php5.6-soap php5.6-json php5.6-fpm php5.6-cli php5.6-gd php5.6-mbstring php5.6-common php5.6-mcrypt php5.6-xml php5.6-curl php5.6-imap php5.6-mysql php5.6-xmlrpc -y && updatedb`

` service php5.6-fpm stop` 

## Install NGINX Web Server and update the config files

**Installing Nginx Web Server**

`apt-get install nginx`

`service nginx stop`

`mv /etc/nginx/nginx.conf /etc/nginx/nginx.conf.back`

` wget -O /etc/nginx/nginx.conf http://ladybirdweb.com/support/uploads/ubuntu16.04/faveo-nginx-conf.txt`

`wget -O /etc/nginx/conf.d/faveo-helpdesk.conf http://ladybirdweb.com/support/uploads/ubuntu16.04/faveo-helpdesk-conf.txt`

**Edit the faveo-helpdesk.conf with your domain name**

`rm -rf /etc/nginx/conf.d/default.conf`

`wget -O /etc/php/5.6/fpm/pool.d/faveo_php.conf http://ladybirdweb.com/support/uploads/ubuntu16.04/faveo_php-conf.txt`

## PHP FPM Configuration file content

If the above link doesn’t work, you can edit the config file manually and put this content

`[faveo_php]`

`user = www-data`

`group = www-data`

`listen = /opt/faveo/run/faveo_php.socket`

`listen.owner = www-data`

`listen.group = www-data`

`pm = dynamic`

`pm.max_children = 5`

`pm.start_servers = 2`

`pm.min_spare_servers = 1`

`pm.max_spare_servers = 3`

`chdir = /`

## Copy Faveo Help Desk from Github

Create a folder for Faveo and clone Faveo Help Desk Community latest release from Github to it

` mkdir -p /opt/faveo/log && mkdir -p /opt/faveo/run`

` git clone https://github.com/ladybirdweb/faveo-helpdesk.git /opt/faveo/faveo-helpdesk`

`chown www-data:www-data /opt/faveo -R`

`chmod -R 755  /opt/faveo`

`chmod -R 755  /opt/faveo/faveo-helpdesk/storage`

`chmod -R 755  /opt/faveo/faveo-helpdesk/bootstrap`

`curl http://ladybirdweb.com/support/uploads/ubuntu16.04/nginx-help.txt`

## Copy Faveo Help Desk via SSH

Incase you want to upload the Faveo files from your local system to your server and not use Github, then follow this step

`scp username@source:/location/to/file username@destination:/where/to/put`
 
## Start Mysql and create database for Faveo

`service mysql start`

`mysql_secure_installation`

## In this method enable mysql with strong password

`mysql -u root -p`

`CREATE DATABASE faveo;`

`GRANT ALL PRIVILEGES ON faveo.* TO 'faveouser'@'localhost' IDENTIFIED BY 'faveouserpass';`

`FLUSH PRIVILEGES;`

`quit`

## Start all services
`service php5.6-fpm start`

`service nginx start`

`service mysql start`

## Install Composer

Change the directory to faveo folder

`curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer`
 
## Setup Cron Job

We are using default localhost URL where Faveo is installed here, you can change the URL based on your system setting and IP address

`crontab -e`

`* * * * * php /path/to/faveo/artisan schedule:run >> /dev/null 2>&1`
 
## Start Installation

Open Faveo Helpdesk URL in the browser and follow the installation wizard