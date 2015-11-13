# Welcome to the 3dlh wiki! #

## Get project ##

```
cd /var/www
chmod -R 777 ../www
git clone https://github.com/Servuc/3dlh.git
```

## Config Apache 2 ##

In file : `/etc/apache2/sites-available/3dlh.conf` :+1: 
```
<VirtualHost *:80>

      ServerName localhost
      ServerAdmin webmaster@localhost
      DocumentRoot /var/www/3dlh/3dlh/webroot/

      <Directory /var/www/3dlh/3dlh/webroot/>
        DirectoryIndex index.php index.html
        Options All
        AllowOverride All
        Require all granted
      </Directory>

      # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
      # error, crit, alert, emerg.
      # It is also possible to configure the loglevel for particular
      # modules, e.g.
      #LogLevel info ssl:warn

      ErrorLog ${APACHE_LOG_DIR}/error.log
      CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

And execute : 

̀`sudo a2ensite 3dlh;sudo service apache2 restart`