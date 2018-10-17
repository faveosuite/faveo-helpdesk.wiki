# Introduction

This document will list on how to install fresh Faveo Helpdesk on a new CentOS, Ubuntu and Debian Server using a script.

**Steps:**

Download the script, you don’t have to manually download. Just need to run the commands listed below.
Give permission to script
Execute the script

## Pre Requirements

* Wget 
* Unzip

```
# yum install -y wget unzip
```

**Note:** 
Run this script only in a newly created server which is not having any valuable data. 
Don’t run this script for Faveo helpdesk upgrade, this is only for fresh installation of Faveo helpdesk
This script works only on Faveo Helpdesk Community version

## Start Installation

**Step 1:**  Download the script
```
# wget https://www.faveohelpdesk.com/user-manual/faveohelpdesk-scripts/Faveo-helpdesk.zip
```

**Step 2:** Unzip the file
```
# unzip Faveo-helpdesk.zip
```

**Step 3:** open the extracted folder
```
# cd Faveo-helpdesk
```

**Step 4:** Give permission to script
```
# chmod +x install.sh
```

**Step 5:** Execute the script
```
# ./install.sh
```

In the last step script will show the id & password to login to Faveo. Open the browser and access Faveo URL and login with the id & password given on screen.

## Start Gui Installation

Now you can install Faveo via [GUI](https://github.com/ladybirdweb/faveo-helpdesk/wiki/GUI-Install-Wizard) Wizard or [CLI](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Install-Faveo-via-CLI).

You can access Faveo url in the browser

**PS:** 
* You have to reset the firewall and iptables to your specifications
* You need to follow steps yourself to harden the security of your server, server security is not covered in this article
* Always use SSL/HTTPS URL for Faveo