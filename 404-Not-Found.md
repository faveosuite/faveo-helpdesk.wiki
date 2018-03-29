If you are getting an error similar to the following while opening the webapp:
```
Error -
The requested URL /install was not found on this server.
```
Then it is very likely that `mod_rewrite` is not yet enabled for your web application server. Please turn it on, restart the Apache/Nginx web server and refresh the page

If you are not using Apache, just check if search engine friendly url are enabled on your web server