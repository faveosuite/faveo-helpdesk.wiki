

**Description** :
To create an alternative installer outside Faveo Helpdesk to install Faveo Helpdesk via one step installation.


**Parameters** :

Name| Data Type| Required/Optional|Description
--- | --- | --- | ---
*default* | *String* | *Required* | *Faveo makes connection with databases and running queries extremely simple across a variety of database.Currently Faveo supports three database systems (mysql,pgsql,sqlsrv)*
*host* | *String* | *Required* | *Here goes the database server IP address*
*databasename* | *String* | *Required* | *Name of database*
*dbusername* | *String* | *Required* | *Database user name*
*dbpassword* | *String* | *Required* | *Database user’s password*
*port* | *Integer* | *Optional* | *Port has to be filled if required. In some cases port are required to connect to the database server.Eg:- 8888*
*firstname* | *String* | *Required, Alphabetical* | *first name of Admin*
*lastname* | *String* | *Required, Alphabetical* | *last name of Admin*
*email* | *String* | *Required, Email* | *email of admin*
*username* | *String* | *Required* | *Username of the admin / could be admin*
*password* | *String* | *Required* | *Password (min:6)*
*timezone* | *String* | *Required* | *Below are the mentioned the list of time-zones supported by Faveo</br> Pacific/Midway<br/>US/Samoa<br/>US/Hawaii<br/>US/Alaska<br/>US/Pacific<br/>America/Tijuana<br/>US/Arizona<br/>US/Mountain<br/>America/Chihuahua<br/>America/Mazatlan<br/>America/Mexico_City<br/>America/Monterrey<br/>Canada/Saskatchewan<br/>US/Central<br/>US/Eastern<br/>US/EastIndiana<br/>America/Bogota<br/>America/Lima<br/>America/Caracas<br/>Canada/Atlantic<br/>America/La_Paz<br/>America/Santiago<br/>Canada/Newfoundland<br/>America/Buenos_Aires<br/>Greenland<br/>Atlantic/Stanley<br/>Atlantic/Azores<br/>Atlantic/Cape_Verde<br/>Africa/Casablanca<br/>Europe/Dublin<br/>Europe/Lisbon<br/>Europe/London<br/>Africa/Monrovia<br/>Europe/Amsterdam<br/>Europe/Belgrade<br/>Europe/Berlin<br/>Europe/Bratislava<br/>Europe/Brussels<br/>Europe/Budapest<br/>Europe/Copenhagen<br/>Europe/Ljubljana<br/>Europe/Madrid<br/>Europe/Paris<br/>Europe/Prague<br/>Europe/Rome<br/>Europe/Sarajevo<br/>Europe/Skopje<br/>Europe/Stockholm<br/>Europe/Vienna<br/>Europe/Warsaw<br/>Europe/Zagreb<br/>Europe/Athens<br/>Europe/Bucharest<br/>Africa/Cairo<br/>Africa/Harare<br/>Europe/Helsinki<br/>Europe/Istanbul<br/>Asia/Jerusalem<br/>Europe/Kiev<br/>Europe/Minsk<br/>Europe/Riga<br/>Europe/Sofia<br/>Europe/Tallinn<br/>Europe/Vilnius<br/>Asia/Baghdad<br/>Asia/Kuwait<br/>Africa/Nairobi<br/>Asia/Riyadh<br/>Asia/Tehran<br/>Europe/Moscow<br/>Asia/Baku<br/>Europe/Volgograd<br/>Asia/Muscat<br/>Asia/Tbilisi<br/>Asia/Yerevan<br/>Asia/Kabul<br/>Asia/Karachi<br/>Asia/Tashkent<br/>Asia/Kolkata<br/>Asia/Kathmandu<br/>Asia/Yekaterinburg<br/>Asia/Almaty<br/>Asia/Dhaka<br/>Asia/Novosibirsk<br/>Asia/Bangkok<br/>Asia/Ho_Chi_Minh<br/>Asia/Jakarta<br/>Asia/Krasnoyarsk<br/>Asia/Chongqing<br/>Asia/Hong_Kong<br/>Asia/Kuala_Lumpur<br/>Australia/Perth<br/>Asia/Singapore<br/>Asia/Taipei<br/>Asia/Ulaanbaatar<br/>Asia/Urumqi<br/>Asia/Irkutsk<br/>Asia/Seoul<br/>Asia/Tokyo<br/>Australia/Adelaide<br/>Australia/Darwin<br/>Asia/Yakutsk<br/>Australia/Brisbane<br/>Australia/Canberra<br/>Pacific/Guam<br/>Australia/Hobart<br/>Australia/Melbourne<br/>Pacific/Port_Moresby<br/>Australia/Sydney<br/>Asia/Vladivostok<br/>Asia/Magadan<br/>Pacific/Auckland<br/>Pacific/Fiji*
*datetime* | *String* | *Required* | *Below are mentioned the required format for date formats<br/>d/m/Y H:i:s<br/>d.m.Y H:i:s<br/>d-m-Y H:i:s<br/>m/d/Y H:i:s<br/>m.d.Y H:i:s<br/>m-d-Y H:i:s<br/>Y/m/d H:i:s<br/>Y.m.d H:i:s<br/>Y-m-d H:i:s*


**HTTP Method** : GET

**URL Request Example** :

**Url to config database** :

http://www.website.com/support/api/v1/database-config?database=mysql&host=localhost&databasename=dbname&dbusername=root&dbpassword=anything&port=8888

**1. If you have public in your URL then try this mentioned below** :

http://www.website.com/support/public/api/v1/database-config?database=mysql&host=localhost&databasename=dbname&dbusername=root&dbpassword=anything&port=8888

**Parameters** :

```
  1.Database
  2.Host
  3.Databsename
  4.Databaseusername
  5.Databasepassword
  6.Port
```


**2. Url to migrate database and create admin credentials** :

http://www.website.com/support/api/v1/system-config?firstname=admin&lastname=admin&email=admin%40faveo.com&username=admin%40faveo.com&password=demopass&timezone=Asia%2FKolkata&datetime=d%2Fm%2FY+H%3Ai%3As
If you have public in your URL then try this mentioned below
http://www.website.com/support/public/api/v1/system-config?firstname=admin&lastname=admin&email=admin%40faveo.com&username=admin%40faveo.com&password=demopass&timezone=Asia%2FKolkata&datetime=d%2Fm%2FY+H%3Ai%3As


**Parameters** :

```
 1.firstname
 2.lastname
 3.email
 4.username
 5.password
 6.timezone
 7.datetime

```

**Explanation of the URL’s** :

**Here we have two urls** :

1.In the first url one can configure the config database file.
2.In the second url one needs to migrate the database and register the user details to the database.

**Response** :

**Success response** :

```
{‘response'=>'success','status'=>'1'}
```

**Failure response** :

**For re-installation** :

```
{'response'=>'fail','reason'=>'this system is already installed', 'status'=>'0'}
```
 

**For insufficient/error in parameters** :

* {"response":"fail","reason":"The firstname field is required,The lastname field is required,The email field is required,The username field is required,The password field is required,The timezone field is required,The datetime field is required","status":"0"}
* {"response":"fail","reason":"The database field is required,The host field is required,The databasename field is required,The dbusername field is required","status":"0"}
* {'response'=>'fail','reason'=>'insufficient parameters','status'=>'0'}
* {'response'=>'fail','reason'=>'Invalid time-zone','status'=>'0'}
* {'response'=>'fail','reason'=>'invalid date-time format','status'=>'0'}



