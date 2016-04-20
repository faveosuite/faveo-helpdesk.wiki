## Enhancements
*     Ticket Workflow
*     Ticket Overdue Listing
*     In App Notification
*     Cron job separate settings
*     Select all to delete permanently from trash
*     Added Read Unread features in ticket listing pages
*     User linking to where ever usernames are displayed
*     Attachment upload-able while creating ticket from client panel
*     Enhanced email check while setting emails
*     Ticket rating enhanced

## Bug Fixed
*     Date sorting issue fixed
*     Department folder issue fixed
*     Group update issue fixed
*     Templates issue fixed
*     Email checking issue fixed
*     Ticket rating issue fixed

## Updating from 1.0.6.10 to 1.0.7
### Database Update
To update copy Updatedatabase.sql from Github Project-folder/DB/update from 1.0.6.10 to 1.0.7/Updatedatabase.sql
       
Please take a backup backup of your database before following this step. Import this file to your existing Faveo database. 

### File System update
Please take a backup backup of your existing Faveo files before following this step. Download latest release files from Github and replace into existing Faveo folder. 

**Don’t replace these files/folder:**
* .env file in the root directory.
* config/database.php file.
* config/lfm.php file.
* public/lb-faveo/media.
* public/photos.
