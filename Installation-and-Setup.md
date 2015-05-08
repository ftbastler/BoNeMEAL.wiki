## Pre-Installation
BoNeMEAL is built upon Laravel for great performance and reliability. The Laravel framework has a few [server requirements](http://laravel.com/docs/5.0#server-requirements):

* PHP >= 5.4
* Mcrypt PHP Extension
* OpenSSL PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* PHP JSON extension

If your webserver is running Apache then `mod_rewrite` should be installed.
Please make sure that the directory / sub-directory in which you are installing the application is empty.

## 1. Download
You can download BoNeMEAL for free here at [GitHub](https://github.com/ftbastler/BoNeMEAL/releases).

## 2. Installation
Unzip the archive to the prepared directory on your webserver.

**Be sure that *nobody* can access the `/application` directory or any subfolder or files of the application directory. Otherwise the web app will be easily hackable.**

If you run the application in a subdirectory you might also have to customize the `.htaccess` file and set the `RewriteBase` accordingly before you can continue.

After you are done, navigate to `/install` to start the install wizard and follow the instructions.

## 3. Setup
Login with the superuser account you have just created and go to `Configuration > Servers > Add Server`.
Fill out the form and make sure the web app can access the MySQL database you have set.