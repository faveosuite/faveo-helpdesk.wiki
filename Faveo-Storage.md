Faveo Provides two kind of storage
* **File system**
* **Database**

File system further is divided in two kind of storage
* **Private** - To store ticket attachments
* **Public** - To store KB files

Private folder content are not publicly accessible, whereas public folder content are publicly accessible.

**Private folder path:** storage/app/private
**Public folder path:**  Public/Upload

**Tips:**
* Make sure private folder file permission is changed to 1024 or 0644 so its' not publicly accessible.
* To change between database to file system go to Admin Panel >> Settings >> Storage