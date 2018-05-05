## 1. Install MySQL and Apache modules
* Recommended: Download [XAMPP](https://www.apachefriends.org/download.html) (make sure you choose PHP 5.6 version) and install everything. 
* Alternatively, you can install [MySQL](https://dev.mysql.com/downloads/mysql/) and [Apache](https://httpd.apache.org/download.cgi). See [this tutorial](https://www.tecmint.com/install-different-php-versions-in-ubuntu/) for info on installing php 5.6.

## 2. Install git

See ["Getting Started - Installing Git"](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) for guide on installing the git client.

For the rest of the wiki, use your terminal or [Git Bash](https://gitforwindows.org/)(Windows) for running the commands

## 3. Add ssh key (optional)

See ["Connecting to GitHub with SSH"](https://help.github.com/articles/connecting-to-github-with-ssh/) to set up authenticating to github via SSH instead of username/password.

## 4. Install Laravel framework tools
1. Download and install [Composer](https://getcomposer.org/download/)
2. Install Laravel:
```
composer global require "laravel/installer"
```
* If you're not using Xampp, you'll probably need some additional php modules. Run `sudo apt-get install php5.6-zip php5.6-xml php5.6-sqlite`. 

## 5. Clone project
```
git clone https://github.com/SmartCampusUWindsor/smartcampus-api.git
cd smartcampus-api
composer post-clone
```
`composer post-clone` will install project dependencies, and create the .env file with a new app key.
You can run `composer test` at this point to verify everything works.

## 6. Create a MySQL database
Depending on whether you are using XAMPP or MySQL server directly:

***

### XAMPP: 
1. Start Apache and MySQL servers. 
2. Go to "Admin" for MySQL to open the control panel.
3. Once in phpMyAdmin, create a database for the app.

### MySQL: 
Create a database:
```
mysql -u root -p -e 'CREATE DATABASE smart_campus;'
```

***

Place credentials for the new database in `smartcampus-api/.env`:
```
DB_HOST=localhost
DB_DATABASE=smart_campus
DB_USERNAME=root
DB_PASSWORD=
```

Create/update tables:
```
php artisan migrate
```

If you want to populate tables with fake data:
```
php artisan db:seed
```

## 7. Start development server
```
php artisan serve
```
Use `ctrl-c` to stop. 

## 8. Making requests

Use curl/[Postman](https://www.getpostman.com/) to make requests to localhost:8000/api

```
curl -H "Content-Type: application/json" \
     -H "Accept: application/json" \
     -X POST \
     -d '{"user":{"username":"test", "email":"test@user.ca", "password":"test"}}' \
     http://localhost:8000/api/user/register
```

# Serving with Apache (optional)

If you wish to serve with Apache (or emulate production environment), one possible way is to alter the `DocumentRoot` and `Directory` fields in Apache's httpd.conf file. This will use something like `/var/www/html` or `/xampp/htdocs` by default.

1. Open httpd.conf (XAMP: Click "Config" for Apache.)

2. Find and change `DocumentRoot` and `Directory` to the path for the cloned repo's `public_html` folder
```
DocumentRoot "/path/to/smartcampus-api/public_html"
<Directory "/path/to/smartcampus-api/public_html">
```

3. Allow Authorization headers

Add the following to public_html/.htaccess
```
RewriteEngine On
RewriteCond %{HTTP:Authorization} ^(.*)
RewriteRule .* - [e=HTTP_AUTHORIZATION:%1]
```

Ref: https://github.com/tymondesigns/jwt-auth/wiki/Authentication

Now start Apache, and make requests to `localhost:80` instead of `localhost:8000`