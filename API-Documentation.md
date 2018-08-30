# Overview
The HTTP API provides a simple way to integrate the functionality of our Faveo platform with your Application. You can leverage existing HTTP libraries available in almost all programming languages and try out or test the API easily using your favorite browser.

This document is explaining how to call a Faveo API and what will be response format. 

**Base Url :**  [www.stablehelpdeskc.faveodemo.com](https://www.stablehelpdeskc.faveodemo.com)

# Getting Started
**Note**
It is a good practice to URL encode all values when sending them via the HTTP API. This is especially required when Customer details, Contact details, Passwords, etc. contain special characters.

**Additional Information**
[HTML URL Encoding Reference](https://www.w3schools.com/tags/ref_urlencode.asp)

**Note :** When you try to access any API you should pass the Authentication token.The token you will get from te authentication API with your credentials.
# Response Formats
## Available Response Formats
The HTTP API currently supports the following response formats:
* XML
* JSON
## Requesting a specific Response Format
You can specify the required Response Format as an extension to the URL path as illustrated below:

**Example (JSON):** `/api/v1/json`

**Example (XML):** `/api/v1/xml`

**Note**
* JSON response is returned by default, if no response format is specified.
* XML response API is still under construction. ONLY JSON AVAILABLE FOR NOW

**For testing api_key:**  b8q3gMjJ484JTXsxRQyoZccYlruWM0lW

**Authentication Details**

**Admin Username:** `demo_admin`

**Admin Password:** `demopass`

**Note :** For security reasons, you should always send API requests using HTTPS. In a fresh installation of faveo, API feature is disabled by default. It can be enabled by going into the admin panel > setting > api  and enabling API under API Configuration. 
API key is not mandatory by default but it can be made mandatory by going into the admin panel > setting > api  and enabling “API key mandatory” under API Configuration. It generates an API key, which has to be passed with all the APIs for APIs to be accessible.


***Common API's***
* [Access and authentication](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Access-and-Authentication)
* [Register a User](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Register-a-User)
* [Get Authenticated User](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Authenticated-User)
* [Check URL](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Check-URL)
* [Create Ticket](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Create-Ticket)
* [Reply to a ticket](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Reply-Ticket)
* [Edit a ticket](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Edit-Ticket)
* [Delete a ticket](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Delete-a-Ticket)
* [Open Tickets](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Opened-Tickets)
* [Unassigned Tickets](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Unassigned-Tickets)
* [Closed Tickets](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Closed-Tickets)
* [Get all agents](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-all-Agents)
* [Get all teams](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-All-Teams)
* [Search Customers](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Search-Customers)
* [Customers Specific information](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Customers---Specific-information)
* [Fetch one customer by id](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Customer)
* [Ticket Thread](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Ticket-Threads)
* [Get all help topic](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Help-Topics)
* [Get all sla plans](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-SLA-Plans)
* [Get all priorities](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Priorities)
* [Get all department](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Departments)
* [Get all tickets](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Tickets)
* [Get inbox](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Inbox)
* [Create internal note](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Create-Internal-Note)
* [Get trash tickets](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Trash)
* [Get tickets by agents](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Tickets-By-Agent)
* [Get tickets by specific user](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Tickets-By-User)
* [Create collaborator](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Collaborator-Create)
* [Search for collaborator](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Collaborator-Search)
* [Collaborator fetch associated with ticket](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Collaborator-Fetch-Associated-with-Ticket)
* [Collaborator remove](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Collaborator-Remove)
* [Dependency API](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Dependency-API)
* [Get specific ticket details](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Get-Specific-Ticket-Details)
* [Faveo tickets API with filters and order](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Faveo-tickets-API-with-filters-and-order)
* [Webhook integration](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Webhook-Integration)
* [Installer API](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Installer-API)

