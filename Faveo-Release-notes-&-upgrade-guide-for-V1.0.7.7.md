## Bug Fixed

*     Removed multifile writing for installation.
*     Bug fixed on Installation for unwanted redirection back to first step
*     Email subject issue fixed for encrypted formats
*     Close ticket workflow issue fixed

## Updating from 1.0.7.6 to 1.0.7.7

### File System update

Please take a backup of your existing Faveo files before following this step. Download latest release files from Github and replace into existing Faveo folder.

**Don’t replace these files/folder:**

* .env file in the root directory.
* public/lb-faveo/media.
* public/photos.

**Add these to .env file**

* APP_BUGSNAG=true
* APP_URL=** enter your app url here **
* DB_INSTALL=1