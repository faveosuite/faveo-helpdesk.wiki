## Introduction

This document will list steps to install Faveo Helpdesk on a new CentOS server.

We will install following dependencies in order to make Faveo Help Desk work
- NGINX
- PHP 5.6
- PHP Extensions 
- MariaDB
- Composer
- Cron Job

## Configure IPtables

`iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

`iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 80 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

`iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 443 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

## Create a user for faveo and Install common packages

`useradd -r www-data && usermod -G www-data www-data`

`apt-get update && apt-get -y upgrade`

`apt-get install python-software-properties git curl openssl vim -y`

`apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xcbcb082a1bb943db`

`wget https://www.dotdeb.org/dotdeb.gpg && apt-key add dotdeb.gpg`

## Update all the Repos

`vi /etc/apt/sources.list`

**Copy this content to above file**

`deb [arch=amd64,i386] http://mariadb.biz.net.id/repo/10.2/debian jessie main `

`deb-src http://mariadb.biz.net.id/repo/10.2/debian jessie main`

`deb http://packages.dotdeb.org jessie-nginx-http2 all`

`deb-src http://packages.dotdeb.org jessie-nginx-http2 all`

`deb http://packages.dotdeb.org wheezy all`

`deb-src http://packages.dotdeb.org wheezy-php56 all`


## Install MariaDB and create DB

`apt-get update`

`apt-get install mariadb-client mariadb-server -y`

`mysql_secure_installation`

`mysql -u root –p`

`MariaDB [(none)]> CREATE DATABASE faveo;`

`MariaDB [(none)]> GRANT ALL PRIVILEGES ON faveo.* TO 'faveouser'@'localhost' IDENTIFIED BY 'faveouser_passwd';`

`MariaDB [(none)]> FLUSH PRIVILEGES;`

`MariaDB [(none)]> \q`

## Install PHP and its Extensions

`apt-get install nginx php5-fpm php5-cli php5-mcrypt php5-gd php5-mysql php5-imap php5-curl -y`

`php5enmod mcrypt`

`curl -sS https://getcomposer.org/installer | php`

`mv composer.phar /usr/local/bin/composer`

`vim /etc/nginx/sites-available/faveo`

**Copy the below content to above file**

`server {`

`listen 443 default;`

`server_name your_faveo_site;`

`ssl on;`

`ssl_certificate /etc/nginx/ssl/faveo.crt;`

`ssl_certificate_key /etc/nginx/ssl/faveo.key;`

`ssl_session_timeout 5m;`

`ssl_ciphers 'AES128+EECDH:AES128+EDH:!aNULL';`

`ssl_protocols TLSv1 TLSv1.1 TLSv1.2;`

`ssl_prefer_server_ciphers on;`

`root  /path/to/faveo;`

`index index.html index.htm index.php;`

`charset utf-8;`

`location / {`

`try_files $uri $uri/ /index.php?$query_string;`

`}`

`location = /favicon.ico { access_log off; log_not_found off; }`

`location = /robots.txt { access_log off; log_not_found off; }`

`access_log /var/log/nginx/faveo.access.log;`

`error_log /var/log/nginx/faveo.error.log;`

`sendfile off;`

`location ~ \.php$ {`

`fastcgi_split_path_info ^(.+\.php)(/.+)$;`

`fastcgi_pass unix:/var/run/php5-fpm-www-data.sock;`

`fastcgi_index index.php;`

`include fastcgi_params;`

`fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`

`fastcgi_intercept_errors off;`

`fastcgi_buffer_size 16k;`

`fastcgi_buffers 4 16k;`

`}fig`

`location ~ /\.ht {`

`deny all;`

`}`

`}`

`server {`

`listen 80;`

`server_name your_faveo_site;`

`add_header Strict-Transport-Security max-age=2592000;`

`rewrite ^ https://$server_name$request_uri? permanent;`

`}`

#Change your_faveo_site with your domain name and change the faveo path in line 12 /root

`ln -s /etc/nginx/sites-available/faveo /etc/nginx/sites-enabled/faveo`

## Configure PHP-FPM

`nano /etc/php5/fpm/pool.d/www-data.conf`

Copy the below content into this file

`[www-data]`

`user = www-data`

`group = www-data`

`listen = /var/run/php5-fpm-www-data.sock `

`listen.owner = www-data`

`listen.group = www-data`

`listen.mode = 0666 `

`pm = ondemand `

`pm.max_children = 5 `

`pm.process_idle_timeout = 10s; `

`pm.max_requests = 200 `

`chdir = /`

Save and quit

Removing default file

`rm /etc/php5/fpm/pool.d/www.conf `

Restart PHP FPM service

`service php5-fpm restart`

## Generate SSL Certificate

`mkdir -p /etc/nginx/ssl`

`cd /etc/nginx/ssl`

`openssl genrsa -des3 -passout pass:x -out faveo.pass.key 2048`

`openssl rsa -passin pass:x -in faveo.pass.key -out faveo.key`

`rm faveo.pass.key`

`openssl req -new -key faveo.key -out faveo.csr`

`openssl x509 -req -days 365 -in faveo.csr -signkey faveo.key -out faveo.crt`

## Create a folder for Faveo and clone Faveo Help Desk Community latest release from Github to it

`mkdir -p /opt/faveo/log && mkdir -p /opt/faveo/run `

`git clone https://github.com/ladybirdweb/faveo-helpdesk.git /opt/faveo/faveo-helpdesk`

`chown -R www-data:www-data /opt/faveo`

`chmod -R 755  /opt/faveo`

`rm -rf /opt/faveo/faveo-helpdesk/example.env`

## Install Composer

**Change the directory to faveo**

`composer install --no-dev -o`

`/etc/init.d/nginx restart`

## Setup Cron

We are using default localhost URL where Faveo is installed, you can change the URL based on your system setting and IP address

`crontab -e`

`* * * * * php /path/to/run/artisan schedule:run >> /dev/null 2>&1`

## Start Installation

Open Faveo Helpdesk URL in the browser and follow the installation wizard