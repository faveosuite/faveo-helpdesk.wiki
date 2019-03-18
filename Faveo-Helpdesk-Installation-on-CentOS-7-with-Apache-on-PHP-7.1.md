### Downloading **FAVEO**
```diff
1.To download paid and freelancer versions of FAVEO visit
+ https://billing.faveohelpdesk.com
2.To download FAVEO COMMUNITY visit
+ https://github.com/ladybirdweb/faveo-helpdesk
```


### Install necessary dependency packages using RPM package manager
```diff
1.Install latest epl release
- rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
2.Install webtatic package
- rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
```


### Install Apache web server and necessary tools using yum package manager
```diff
1.Install Git, Curl, Zip, Unzip, Wget, Openssl and Apache
- yum install -y git curl openssl zip wget unzip httpd && systemctl enable httpd && systemctl start httpd

2.Install Composer using Curl
- curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/bin/composer && chmod +x /usr/bin/composer

3.Install PHP 7.1 and required extension
- yum install -y  php71w-cli.x86_64 php71w-common.x86_64 php71w-fpm.x86_64 php71w-gd.x86_64 php71w-mbstring.x86_64 php71w-mcrypt.x86_64 php71w-mysql.x86_64 php71w-odbc.x86_64 php71w-pdo.x86_64 php71w-xml.x86_64 mod_php71w php71w-opcache php71w-imap.x86_64 php71w-bcmath.x86_64
```


### Install MySQL
**FAVEO** uses a MySQL database to store all settings and data. You will be asked to enter database details during the installation process, so best to create one beforehand
```diff
1. Install MySQL and configure
- yum install -y mariadb-server mariadb && systemctl enable mariadb && systemctl start mariadb && mysql_secure_installation

Note: The prompt will ask you for your current root password. Since you just installed MySQL, you most likely won’t have one, so leave it blank by pressing enter. Then the prompt will ask you if you want to set a root password. Go ahead and enter Y, and follow the instructions

2.Create a database for FAVEO

a.Login to MySQL
- mysql -u root -p

b.Create a database called faveo
- CREATE DATABASE faveo;

c.Create a database user and give permission to access faveo database
- GRANT ALL PRIVILEGES ON faveo.* TO 'faveouser'@'localhost' IDENTIFIED BY 'faveouserpass';

Note : "faveo" is the database name, "faveouser" is the username and "faveouserpass" is the password for faveouser

d.Type quit to exit from MySQL console
- quit
```


### Installing Ioncube loader
Other than FAVEO ENTERPRISE and COMMUNITY all free and paid premium versions is encrypted using Ioncube to protect the source code. These days most servers/webhosts have Ioncube support compiled into the PHP build by default so you don't normally need to do anything extra for it. However if you find you do need to install Ioncube on your server, then you can can follow below steps
```diff
1.Download Ioncube loader using wget
- wget http://downloads3.ioncube.com/loader_downloads/ioncube_loaders_lin_x86-64.tar.gz

2.Un-tar downloaded Ioncube loader files
- tar xfz ioncube_loaders_lin_x86-64.tar.gz

3.Check your PHP extension directory using
- php -i | grep extension_dir

4.Copy ioncube loader to PHP extension directory based on your php version
- cp ioncube/ioncube_loader_lin_7.1.so /usr/lib64/php/modules

Note : where /usr/lib64/php/modules/ will be the php extension directory
```


### Configure php.ini for Ioncube loader
```diff
1.Open php.ini file in vi editor
- vi /etc/php.ini

2.Add the below line to php.ini file
zend_extension = /usr/lib64/php/modules/ioncube_loader_lin_7.1.so

3. By checking php version we can verify the Ioncube loader installed version
- php -v
```


### Configure Faveo on server
```diff
1.Create a directory for FAVEO
- mkdir -p /var/www/faveo

2.Upload FAVEO files
+ upload to /var/www/faveo and name the FAVEO folder as faveo-helpdesk

3.Set the right permissions on the Faveo folder
- chmod -R 755 /var/www/faveo/faveo-helpdesk && chown -R apache:apache /var/www/faveo/faveo-helpdesk
```


### Configure Apache to work with FAVEO files
```diff
1.Create faveo-helpdesk.conf using vi editor
- vi /etc/httpd/conf.d/faveo-helpdesk.conf

2.Copy and paste below contents to faveo-helpdesk.conf file

<VirtualHost *:80>
ServerName localhost
ServerAdmin webmaster@localhost
DocumentRoot /var/www/faveo/faveo-helpdesk/public
<Directory /var/www/faveo/faveo-helpdesk>
AllowOverride All
</Directory>
ErrorLog /var/log/httpd/faveo-error.log
</VirtualHost>

3.Restart Apache service
- systemctl restart httpd.service
```


### Create a cron job for FAVEO 
Cron job is to fetch emails from your email id to create tickets
```diff
1.Open crontab file for user apache
- crontab -u apache -e

2.Add the below line at the end of the file
* * * * * /usr/bin/php /var/www/faveo/faveo-helpdesk/artisan schedule:run >> /dev/null 2>&1

Note : This cron is set for every 1 minute fetching
```


### Optional configurations
If you are using firewalld open port 80, 443, 587, 993
```diff
1.Open port 80
- firewall-cmd --permanent --zone=public --add-port=80/tcp

2.Open port 443
- firewall-cmd --permanent --zone=public --add-port=443/tcp

Note : Open other ports also if required
```

### Start **FAVEO** Installation
```
1.Open your server ip/domain in browser to install Faveo
```

### Related articles
- Install Faveo via [GUI](https://github.com/ladybirdweb/faveo-helpdesk/wiki/GUI-Install-Wizard) Wizard or [CLI](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Install-Faveo-via-CLI)
- [Redis](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Install-and-configure-Redis,-Supervisor-and-Worker-for-Faveo-on-Centos-7) is recommended for messaging que and improving system performance
- Install Let’s Encrypt free [SSL/HTTPS](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Install-Let%E2%80%99s-Encrypt-SSL-on-CentOS-7-Running-Apache-Web-Server) for Faveo