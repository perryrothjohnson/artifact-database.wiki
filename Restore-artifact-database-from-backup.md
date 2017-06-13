    $ ssh ubuntudb
    
    # restore mysql database
    # note: replace [date] with something like 2017_05_23__04_00_01
    $ cd ~/Dropbox/perry/openshift_backups/collectiveaccess/[date]/
    $ mysql -u root -p collectiveaccess < [date]__collectiveaccess.sql
    
    # restore media folder, then make sure the server can write to it
    $ cd /var/www/html
    $ tar -xvzf ~/Dropbox/perry/openshift_backups/collectiveaccess/[date]/media.tar.gz .
    $ chmod -R 750 media
    $ chmod -R g+w media
