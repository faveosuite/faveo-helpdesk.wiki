# **Introduction**

Redis is written in ANSI C and runs on POSIX systems such as Linux, Mac OS X and Solaris. It can be accessed by applications through its client API library. Redis, which has a relatively rich set of data types when compared to many key-value data stores, holds its database entirely in memory, using the disk only for persistence.

Using Redis with Faveo will maximize the performance with its queue feature. You can keep track of sent mails, unsent mails and delayed mails. Redis has also another feature of caching.

# Installation steps

**Step1**

 Open command terminal and type following command
                         
                                  $ yum install redis -y

**Step2**

 Once the packages and dependencies are installed correctly, type this command

                          $ systemctl start redis.service

 To check the status of Redis type the command

                          $ systemctl status redis.service
                          $ redis-cli ping
 
**Step3**
        
 Once you get the pong reply, then configure the **/opt/faveo/faveo-helpdesk/config/queue.php** by changing 

                            Default' => 'sync' to 'Default' => 'redis' 
 
 and save the configuration 
 
**Step4** 
 
 Change the directory to /opt/faveo/faveo-helpdesk and run the PHP artisan commands
                        
                                    $ cd /opt/faveo/faveo-helpdesk

                                      $ php artisan config:clear

                                      $ php artisan cache:clear

                                      $ php artisan route:clear

                                      $ php artisan view:clear

 **Step5**

 Activate the redis from the admin panel by selecting the queue settings and activating redis from the option

 **Step6**

 After activating redis we have to install supervisor

             $ yum install python-setuptools
             $ easy_install supervisor  
                     or
             $ yum install supervisor

           $ echo_supervisord_conf > /etc/supervisord.conf
  
You will now have access to the following commands to control Supervisor:
    
               $ service supervisord start

               $ service supervisord stop

               $ service supervisord status

               $ service supervisord restart

**Step7**

Once supervisor is installed and restarted then configure it from /etc/supervisord.conf' by adding the below entries

               $ vim /etc/supervisord.conf

                [program:faveo-worker]

                process_name=%(program_name)s_%(process_num)02d

                command=php /opt/faveo/faveo-helpdesk/artisan queue:work redis --sleep=3 --tries=3

                autostart=true

                autorestart=true

                numprocs=8

                redirect_stderr=true

                stdout_logfile=/opt/faveo/faveo-helpdesk/storage/logs/worker.log

**Step8**
After configuring the /etc/supervisord.conf file run the following commands

              $ supervisorctl reread

              $ supervisorctl update

              $ supervisorctl start faveo-worker:*
