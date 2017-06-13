1. delete existing installation on ubuntuDB:`/var/www/html`
2. `git clone` the most up-to-date version of CollectiveAccess providence
3. `chmod -R 750` all the relevant directories that need to be writable, then do `chmod g+w` on them too  
   also see: https://serverfault.com/questions/357108/what-permissions-should-my-website-files-folders-have-on-a-linux-webserver
4. delete `collectiveaccess` database on phpmyadmin
5. create a new `collectiveaccess` database that is empty
6. create a new user `causer` and generate a new password (you'll input this later into `setup.php`)
7. import the `collectiveaccess` db from old installation; from a terminal on the server, type:  
   `$ mysql -u root -p collectiveaccess < database_backup.sql`  
   ref: https://www.liquidweb.com/kb/how-to-back-up-mysql-databases-from-the-command-line/
9. copy over to ubuntuDB `media`, `app/conf/local`, and `setup.php` (if applicable)
10. point the browser to the CollectiveAccess login page (e.g. http://10.11.14.16, not http://10.11.14.16/install !!), and let the webpage prompt you to upgrade the database. Click on the "Click here" link to update the database. Once it's done, the system will be ready for you to login again.