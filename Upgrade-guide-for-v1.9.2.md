## Upgrade guide
### Older version to 1.9.2
Follow [this wiki article](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Upgrade-guide-to-v1.9.0) to update your system to v1.9.0.

Once your system is updated to v1.9.0 then follow the steps mentioned below.
### v1.9.0/ v1.9.1 to v.1.9.2
* Take a backup of your existing FAVEO files.
* Download latest release files and replace into existing FAVEO folder.

#### Files to copy/move from old to new 
* Copy Your old .env file to new path

      > From :- Old-Root-Path

      > To :- New-Root-Path

##### If you have custom language files
* Copy Your custom lang folder
      > From :- Old-Root-Path\resources\lang\ 
      
      > To :- New-Root-Path\resources\lang\

##### User uploaded images and files 
* Copy your 'uploads' folder 

      > From :- Old-Root-Path\public\

      > To :- New-Root-Path\public

##### Ticket attachment files(if file system has been chosen as storage)
* Copy 'app' folder

    > From :- Old-Root-Path\storage

      > To :- New-Root-Path\storage

#### Database Update

Find Updatedatabase.sql Here :- Root-Path\DB\update from 1.9.0 to 1.9.2 and import this in your database.