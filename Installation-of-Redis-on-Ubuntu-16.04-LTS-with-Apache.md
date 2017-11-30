# Introduction

Redis is an open source key-value database. Data in a key-value database has two parts: the key and the value. Because Redis can accept keys in a wide range of formats, operations can be executed on the server and reduce the client's workload. Redis is often used for cache management and speeding up web applications.

Redis is written in ANSI C and runs on POSIX systems such as Linux, Mac OS X and Solaris. It can be accessed by applications through its client API library. Redis, which has a relatively rich set of data types when compared to many key-value data stores, holds its database entirely in memory, using the disk only for persistence.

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



