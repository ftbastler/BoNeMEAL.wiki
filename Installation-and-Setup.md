## 1. Download
You can download BoNeMEAL here: [https://github.com/ftbastler/BoNeMEAL/releases](https://github.com/ftbastler/BoNeMEAL/releases)

## 2. Installation
Upload everything to your webserver. If you can, try to setup your server so the url points directly to the `/public` folder.
**Be sure that one can only access the `/public` folder on your server and _not_ the application's root folder or anything else! Otherwise your application is easily hackable.**

If you run the application in a subdirectory you might also have to customize the `/public/.htaccess` file.

Open `<your server>/install` (or `<your server>/public/install`) in your browser to begin with the setup process.
After that you will be redirected to the home page.

## 3. Setup
Login with the superuser account you have just created and go to `Configuration > Servers > Add Server`.
Fill out the form and make sure the web app can access the MySQL database you have set.