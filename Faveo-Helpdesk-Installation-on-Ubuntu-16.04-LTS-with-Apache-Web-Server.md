# Introduction

This document will list on how to install Faveo Help Desk on a new Ubuntu server.

We will install following dependencies in order to make Faveo Helpdesk work
- Apache
- PHP 7.1
- PHP Extensions: listed in [server requirement](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Server-Requirements) 
- MariaDb
- Composer
- Cron Job

Read the detailed list of [server requirement](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Server-Requirements)

We are using vi editor throughout to open and edit file, you can use nano editor also

## Configure IP Tables
Please note that you have to make changes in the iptables configurations. This allows to open ports that are necessary in Faveo installation.

```
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT

iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

iptables -A OUTPUT -p tcp --sport 80 -m conntrack --ctstate ESTABLISHED -j ACCEPT

iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

iptables -A OUTPUT -p tcp --sport 443 -m conntrack --ctstate ESTABLISHED -j ACCEPT
```
**PS:** You have to reset the firewall and iptables to your specifications
## Create a user for Faveo and Add Repos
```
useradd -r www-data && usermod -G www-data www-data

apt-add-repository -y ppa:ondrej/php &&  apt-get update

apt-add-repository -y ppa:git-core/ppa && apt-get update

apt-get update && apt-get -y install software-properties-common python-software-properties
```

## Install Apache and PHP with Extensions

In this step we install following
- PHP
- Required PHP Extension
- Git
- MariaDb
- Curl
- OpenSSL
- Apache

```
apt-get install curl software-properties-common git sl mlocate dos2unix bash-completion openssl mariadb-server php7.1-xml php7.1-xsl php7.1-mbstring php7.1-readline php7.1-zip php7.1-mysql php7.1-phpdbg php7.1-interbase php7.1-sybase php7.1 php7.1-sqlite3 php7.1-tidy php7.1-opcache php7.1-pspell php7.1-json php7.1-xmlrpc php7.1-curl php7.1-ldap php7.1-bz2 php7.1-cgi php7.1-imap php7.1-cli php7.1-dba php7.1-dev php7.1-intl php7.1-fpm php7.1-recode php7.1-odbc php7.1-gmp php7.1-common php7.1-pgsql php7.1-bcmath php7.1-snmp php7.1-soap php7.1-mcrypt php7.1-gd php7.1-enchant libapache2-mod-php7.1 libphp7.1-embed -y && updatedb`

a2enmod rewrite

a2enmod proxy_fcgi setenvif
```

## Configure a Database for Faveo in MySQL
```

service mysql start

mysql_secure_installation

mysql -u root -p

CREATE DATABASE faveo;

GRANT ALL PRIVILEGES ON faveo.* TO 'faveouser'@'localhost' IDENTIFIED BY 'faveouserpass';

FLUSH PRIVILEGES;

quit

```

## Copy Faveo Help Desk from Github

Create a folder for Faveo and clone Faveo Help Desk Community latest release from Github to it
```
mkdir -p /var/www/html/faveo

git clone https://github.com/ladybirdweb/faveo-helpdesk.git /var/www/html/faveo/

chown www-data:www-data /var/www -R

chmod -R 755  /var/www/html/faveo

chmod -R 755  /var/www/html/faveo/storage

chmod -R 755  /var/www/html/faveo/bootstrap

rm /var/www/html/faveo/.example.env

```
## Copy Faveo Help Desk via SSH

Incase you want to upload the Faveo files from your local system to your server and not use Github, then follow this step

`scp username@source:/location/to/file username@destination:/where/to/put`
 
## Install Composer
```
cd /var/www/html/faveo

php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

php composer-setup.php --install-dir=/usr/local/bin --filename=composer

php -r "unlink('composer-setup.php');"
```
## Create a Virtual Host Configuration
```
vim /etc/apache2/sites-available/faveo.conf
```
**Copy the contents below to above file**
```
<VirtualHost *:80> 

ServerName localhost

ServerAdmin webmaster@localhost

DocumentRoot /var/www/html/faveo/public

<Directory /var/www/html/faveo>

AllowOverride All

</Directory>

ErrorLog ${APACHE_LOG_DIR}/error.log

CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>

```
```

a2ensite faveo.conf

a2dissite 000-default.conf

service apache2 restart

service php7.1-fpm restart

service mysql restart
```
 
## Setup Cron Job

We are using default localhost URL where Faveo is installed, you can change the URL based on your system setting and IP address
```
crontab -e

* * * * * /usr/bin/php /var/www/html/faveo/artisan schedule:run >> /dev/null 2>&1
 ```
## Start Installation

Now you can install Faveo via [GUI](https://github.com/ladybirdweb/faveo-helpdesk/wiki/GUI-Install-Wizard) Wizard or [CLI](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Install-Faveo-via-CLI).

You can access Faveo url in the browser

**PS:** You have to reset the firewall and iptables to your specifications