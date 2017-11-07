<b>First thing First:</b>
First take the backup of Faveo databases along with the filesystem. Copy the Faveo files and create database to new server. Once done, follow the following steps to get Faveo running.<br><br> 
<b>Getting started:</b><br><br>
Once the Faveo is moved to the new server, do the following steps to setup connection in between them. <br><br>
<b>STEP 1:</b> Go to your host database interface. In my case, Its localhost database. I am using phpMyAdmin client
 ![](https://www.faveohelpdesk.com/user-manual/images/faveomigration/image1.png)
<br><br>
<b>STEP 2</b>: Open the table <b>settings_system</b>.
 ![](https://www.faveohelpdesk.com/user-manual/images/faveomigration/image2.png)

<br><br>
<b>STEP 3:</b> In the column of URL, type the respective(new) url of the server.<br><br>
<b>STEP 4:</b> Once done. Save it.<br><br>
<b>STEP 5:</b> Now go to the Faveo installation directory and find <b>.env</b> file.<br><br>
<b>STEP 6:</b> Here you need to update new server database details.Incase database details are same, no need to edit this file. Edit the following :<br><br>
--> Type the name of your host at <b>DB_HOST</b> .<br><br>
--> Type the name of the port at <b>DB_PORT</b> . (leave it blank if you are using default port number)<br><br>
--> Type the name of the database at <b>DB_DATABASE</b>.<br><br>
--> Type the usernme for the database at <b>DB_USERNAME</b>.<br><br>
--> Type the password for the database at<b> DB_PASSWORD</b>.<br><br>

 ![](https://www.faveohelpdesk.com/user-manual/images/faveomigration/image3.png)
 
<b>STEP 7:</b> Now save the file. <br><br>
<b>STEP 8:</b> Now run Faveo.<br><br>
Now you are ready to go!!



