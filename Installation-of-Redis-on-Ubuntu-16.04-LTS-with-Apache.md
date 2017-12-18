# Introduction

Redis is written in ANSI C and runs on POSIX systems such as Linux, Mac OS X and Solaris. It can be accessed by applications through its client API library. Redis, which has a relatively rich set of data types when compared to many key-value data stores, holds its database entirely in memory, using the disk only for persistence.

Using Redis with Faveo will maximize the performance  with its queue feature. You can keep track of sent mails, unsent mails and delayed mails. Redis has also another feature of caching.  

# Installation steps

<b>Step 1:</b> Open command terminal and type following command

  `$ sudo apt-get update && sudo apt-get install redis-server -y`

<b>Step 2:</b> Once the packages and dependencies are installed correctly, type this command
    
   '$ service redis-server start`

   '$ redis-cli ping'

<b>Step 3:</b> Once you get the pong reply, then configure the /opt/faveo/faveo-helpdesk/config/queue.php by changing 
                                 'Default' => 'sync'  to   'Default' => 'redis' 
and save the configuration


<b>Step 4:</b> Change the directory to /opt/faveo/faveo-helpdesk and run the PHP artisan commands

   '$ cd /opt/faveo/faveo-helpdesk'

   '$ php artisan config:clear'

   '$ php artisan cache:clear'

   '$ php artisan route:clear'

   '$ php artisan view:clear'

<b>Step 5:</b> Activate the redis from the admin panel by selecting the queue settings and activating redis from the option

<b>Step 6:</b> After activating redis we have to install supervisor

   '$ apt-get install supervisor'

<b>Step 7:</b> Once supervisor is installed then configure it from 
   
$ vi /etc/supervisor/supervisord.conf' by adding the below entries

                   '    
[program:faveo-worker]

process_name=%(program_name)s_%(process_num)02d

command=php /opt/faveo/faveo-helpdesk/artisan queue:work redis --sleep=3 --tries=3

autostart=true

autorestart=true

numprocs=8

redirect_stderr=true

stdout_logfile=/opt/faveo/faveo-helpdesk/storage/logs/worker.log


After configuring run the following command
   
 '$ supervisorctl reread'

 '$ supervisorctl update'

 '$ supervisorctl start faveo-worker:*'             
          
