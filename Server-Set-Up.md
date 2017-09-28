### Server Set Up (Apache) 

The PHP server should be run from the `public/` directory. This is where the `.htaccess` file and the `index.php` file are stored.
When using an Apache server, this would be the `DocumentRoot`.

**Location of the code**

The code is normally placed in the `htdocs/` folder of the Apache server instance.

*Note: It really doesn't matter the location of the code, as long as the `DocumentRoot` is pointing to the code location.*

**Update the DocumentRoot**

To change the `DocumentRoot` to use the `public/` folder, locate the `httpd.conf` file, which is usually located in
the `conf/` folder within the Apache server. Change the commented lines below to represent the path to the code's `/public`
folder.

```apacheconfig
# httpd.conf
 
...
 
DocumentRoot "path/to/base/directory/public"            # change this
<Directory "path/to/base/directory/public">             # change this
    ...
</Directory>
 
 
...
 
 
<VirtualHost 127.0.0.1>
    DocumentRoot "path/to/base/directory/public"        # change this
    ServerName 127.0.0.1
    <Directory "path/to/base/directory/public">         # change this
        Options FollowSymLinks Indexes ExecCGI
        AllowOverride All
        Order deny,allow
        Allow from 127.0.0.1
        Deny from all
        Require all granted
     </Directory>
</VirtualHost>
```


*Note: the `<VirtualHost>` is not always present in all Apache httpd configurations*

**Add PostgreSQL Dependencies**

Edit the `php.ini` file to include the postgres DLLs

```ini
...
 
;extension=php_pdo_odbc.dll
extension=php_pdo_pgsql.dll     ;uncomment this line
;extension=php_pdo_sqlite.dll
extension=php_pgsql.dll         ;uncomment this line
;extension=php_shmop.dll
 
...
```

Then you need to copy PHP's `libpq.dll` into Apache's `bin/` directory.

### Add Database User Password

Currently in the `bootstrap.php` file the user password for the database is just a placeholder for security reasons.
If you get this error message when running the application:

```
Warning: pg_connect(): Unable to connect to PostgreSQL server: missing "=" after "password]" in connection info string in C:\Program Files (x86)\EasyPHP-Devserver-16.1\eds-www\core\database\Database.php on line 36

Warning: pg_last_error(): No PostgreSQL link opened yet in C:\Program Files (x86)\EasyPHP-Devserver-16.1\eds-www\core\database\Database.php on line 37

Warning: pg_last_error(): supplied resource is not a valid PostgreSQL link resource in C:\Program Files (x86)\EasyPHP-Devserver-16.1\eds-www\core\database\Database.php on line 37
Could not connect:
```

then you need to add in the password. It is shown here in the `bootstrap.php` file:

```php
...
 
$db = new Database('10.11.12.21', '5432',
    'postgres', '[actual password]', // replace with actual password
    'New_DB');
 
...
```