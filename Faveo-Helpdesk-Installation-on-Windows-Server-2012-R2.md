# Introduction

This walkthrough will list steps with screenshots on how to install Faveo Helpdesk on a new Windows Server 2012R2. And if you don't have Windows Server 2012R2. <a href="https://www.microsoft.com/en-in/evalcenter/evaluate-windows-server-2012-r2"> Download it from here. </a>

We will install following dependencies in order to make Faveo Help Desk work
- Web Platform Installer
- PHP 7.1 for IIS Express 
- MySQL Server
- UrlRewrite
- Cron Job(Task Scheduler)

# Prepare your Server for Faveo Installation

**STEP 1. Download & install Web platform installer**

To make the installation easy and smooth, we will be using Web platform Installer. It is a special tool provided by Microsoft for quick installation of most of our requirement. You can download it from following link [https://www.microsoft.com/web/downloads/platform.aspx](https://www.microsoft.com/web/downloads/platform.aspx)


**STEP 2. Install IIS server**

To install IIS, open windows manager and go to Manage button on top. Click add/remover role and select IIS in server Roles and click next..

Select the Server Roles

- File and Storage Services
- Web Server(IIS)

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/1.jpg)

Select the Features

- .NET Framework 3.5 (Full package)
- .NET Framework 4.5 (Full Package)

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/2.jpg)


Click Next and confirm the settings. It will get the IIS installed on the server. To verify the installation, you can type the following url in the browser 

`http://localhost`


**STEP 3. Installation of Packages**

Open the Web Platform Installer and search the following Extensions to add

- PHP 7.1
- PHP Manager for IIS
- URLRewrite
- MySQL for Windows 5.5

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/3.png)

Click on install. It will ask you to set password for mysql ‘root’ user. Enter some strong password and remember it for later use. 

The installation should take few minutes to complete

<u><b>Note:</b> The location of PHP 7.1 in IIS Server is following. You will need this location to add extensions in your websites.</u>

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/12.png)


**STEP 4. Create Database**

Now we need to create a database to be used for Faveo installation. You can use any mysql interface to perform mysql operation. For this tutorial, we will be using Heidi SQL which is freely available and easy to use. Download and Install Heidi SQL from web.

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/4.jpg)

After installation, open the Heidi sql and login to Database with username and password of the mysql server. 

Once logged in create a database in the name of 'faveo'.

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/5.jpg)


**STEP 5. Installation of Faveo**

You need to download Faveo Helpdesk from Faveo billing account or from from Github community. Extract the Faveo content to some folder. 

Copy the Faveo folder to `c:/inetpub/wwwroot/ `


**STEP 6. Import Demo Database for MySQL**

Now we need to import demo database to our mysql database which we just created. 

Open up the Heidi Sql and go to File -> load SQL 

Select demodatabase.sql from DB folder in /faveo/DB/ and execute the sql script by pressing play button.


**STEP 7. Configure .env file for MySQL**

Remove the example.env file from the Faveo folder and Create a new file named '.env' in case example.env doesn't exist, just create a new file .env

Copy the Contents Below and change the 'DB_PASSWORD' to your specified password and save the file.


`APP_ENV=production`

`APP_DEBUG=false`

`APP_KEY=SomeRandomString`

`DB_TYPE=mysql`

`DB_HOST=localhost`

`DB_PORT=3306`

`DB_DATABASE=faveo`

`DB_USERNAME=root`

`DB_PASSWORD=PASSWORD`

`DB_INSTALL=%0%`

`MAIL_DRIVER=smtp`

`MAIL_HOST=mailtrap.io`

`MAIL_PORT=2525`

`MAIL_USERNAME=null`

`MAIL_PASSWORD=null`

`CACHE_DRIVER=file`

`SESSION_DRIVER=file`

`QUEUE_DRIVER=sync`

 
**STEP 8. Configure web.config file for IIS**

Copy the Contents Below and save the file under /faveo/public/ as web.config.

`<?xml version="1.0" encoding="UTF-8"?>`

`<configuration>`

    <system.webServer>

        <rewrite>

            <rules>

                <rule name="Imported Rule 1" stopProcessing="true">`

                    <match url="^" ignoreCase="false" />

                    <conditions logicalGrouping="MatchAll">

                        <add input="{REQUEST_FILENAME}" matchType="IsDirectory" ignoreCase="false" negate="true" />

                        <add input="{REQUEST_FILENAME}" matchType="IsFile" ignoreCase="false" negate="true" />

                    </conditions>

                    <action type="Rewrite" url="index.php" />

                </rule>

            </rules>

        </rewrite>

    </system.webServer>

`</configuration>`


**STEP 9. Give Permissions to the Faveo folder**

We need to give full write permission to following folders 

`/storage`

`/bootstrap/cache`

To give the full write permission right click the folder and go to **properties -> security** . Click on edit button and check full control and write option for following users 

`- Creator`

`- System`

`- IIS_USERS`

Note:


![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/11.jpg)

**STEP 10. Configure IIS Hosting**
 
Open IIS and go to default website.

Click on Basic Setting on the right pane. And set the path of root folder to following 

`C:\inetpub\wwwroot\public`

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/6.jpg)

To Open the Faveo on your your domain , you must set the binding.

Go to Bindings option on right pane and select “HTTP” and edit the hostname to your concern.

![](![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/7.jpg))

Now you can open the browser and enter the IP or Domain Name to open Faveo


**STEP 11. Cron Job(Task Scheduler)**

In Windows there is a task scheduler. You open it by pressing  ![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/windows.png)  +  R and Type "taskschd.msc".

To Setup Schedule task for Faveo. Open Task scheduler on server and follow this steps

Right click Task scheduler and select “create basic task” and enter a name

![](![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/8.jpg))

Select the Task Running options Daily

In program/script field enter the following value: 

`C:\Windows\System32\cmd.exe`

Add following value in Argument :

`/c php "c:\inetpub\wwwroot\artisan" schedule:run`

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/9.jpg)

After that, the schedule task would appear on the list. Right click the task and go to properties -> Triggers

Select the schedule and click Edit and set the cron to run every 10 minutes. You can change according to your needs.

![](https://www.faveohelpdesk.com/user-manual/images/faveoinstallationwindows/10.jpg)


<i><u>Thanks for choosing us. We would love to here from you.</u></i> 











