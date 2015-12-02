BoNeMEAL uses the `MAJOR.MINOR.PATCH` versioning system. This site describes how to update between "minor" and "patch" versions.

# Manually
## 1. Copy your application data
Copy the `/application/storage/database.sqlite`, the `/application/.env` and the `/application/installed.lock` to a save location. If you really want to you could also just backup all your files... 

## 2. Update
Upload the new version of BoNeMEAL to your web server. Then copy the said files back to the application.
Remember to change the "RewriteBase" in the `.htaccess` file if you need to. Also check if the file permissions are still correct (see installation page).

# Using Git
Simply do a `git pull` and you are done.
If your app does not work after that check you file permissions.