# Introduction

Faveo can also be configured with Redis. This will help you a lot to maximize the performance of mails through Faveo. On Faveo, Its configuration is easy. We will go through the steps to configure Redis for Faveo.

# Faveo Redis configuration

<b>Step 1:</b> Open Admin panel and go to Queues icon.

![](https://www.faveohelpdesk.com/user-manual/images/faveoredis/img1.png)

<b>Step 2:</b> Open Queues, You will see Redis option in last. Click on Activate.

![](https://www.faveohelpdesk.com/user-manual/images/faveoredis/img2.png)

These steps will configure Faveo with Redis

# Advance Configuration 

Redis advanced configuration can be done in app/Config/queue.php.

There are 4 parameters in redis configuration section.

<b>Driver :</b> It has to be redis <br />
<b>Connection :</b> It can be connection type (default) <br />
<b>Queue :</b> Name of the queue. You can define the name of the queue <br />
<b>Expire :</b> Queue expiring time (by default 60) <br />


