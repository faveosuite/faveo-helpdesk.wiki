# Introduction

Redis is written in ANSI C and runs on POSIX systems such as Linux, Mac OS X and Solaris. It can be accessed by applications through its client API library. Redis, which has a relatively rich set of data types when compared to many key-value data stores, holds its database entirely in memory, using the disk only for persistence.

Using Redis with Faveo will maximize the performance  with its queue feature. You can keep track of sent mails, unsent mails and delayed mails. Redis has also another feature of caching.  

# Installation steps

<b>Step 1:</b> Open command terminal and type following command

  `$ sudo apt-get update && sudo apt-get install redis-server -y`

<b>Step 2:</b> Once the packages and dependencies are installed correctly, type this command
    
  `$ service redis-server start`

<b>Step 3:</b> To run this at startup of your computer. Type this command:

  `$ update-rc.d redis-server enable` <br />
  `$ update-rc.d redis-server defaults`

<b>Quick tip :</b> Redis, by default, binds itself to localhost (127.0.0.1), if you want to change the address, just update the “bind” key in the config file “/etc/redis/redis.conf”

   `    bind 10.10.100.10`



