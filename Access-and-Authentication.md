
**Description** :
Authenticates a Faveo user by returning an authentication token on successful authentication.
Locating your API Key
Login to your Faveo Admin Panel. 
Click API.
Your unique API Key will be displayed. 
You may generate a fresh API Key by clicking the Generate link.

1. **URL**: api/v1/authenticate


**Parameters** :


Name| Data Type| Required/Optional|Description
--- | --- | --- | ---
*username* | *String* | *Required* | *Username*
*password* | *String* | *Required* | *password*
*api_key* | *String* | *Optional* | *An alphanumeric code that can be used to authenticate your API calls. To make it required login to Admin panel and go to API setting and make it mandatory*

**HTTP Method** : POST

**Response Format** : JSON

**Response** :
Returns json response with the token.This token will be used in all other API’s as authentication purpose.
In case of any errors, an error message will be returned.

**URL Request Example** :
http://productdemourl.com/community/public/api/v1/authenticate?username=demoadmin&password=demopass

**JSON Response Example** :
[Success Response](https://docs.google.com/document/d/1pYxctoSvhI34P2cWk_4f0Ug6SO6FfRKreM3p2z8iu9A/edit)


**Some Common Error** :

**Error Response** :

{
"Error":"invalid_credentials"
"status_code": 401
}





