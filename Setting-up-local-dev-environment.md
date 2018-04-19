## 1. Setup local web server and database server
Simplest way: Download [XAMPP](https://www.apachefriends.org/download.html) (make sure you choose PHP 5.6 version) and install. 
This provides an Apache server and MySQL. You can serve the app through Apache, but it you can also just as easily use the php dev server with `php artisan serve`. We only need to use the MySQL and PHP5.6 modules.

## 2. Install git

See ["Getting Started - Installing Git"](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) for guide on installing the git client.

## 3. Add ssh key (optional)

See ["Connecting to GitHub with SSH"](https://help.github.com/articles/connecting-to-github-with-ssh/) to set up authenticating to github via SSH instead of username/password.

## 4. Install Laravel and composer
Composer 
Download and install from https://getcomposer.org/download/

Laravel
```
composer global require "laravel/installer"
```

## 5. Clone project and run install script
"post-clone" will install project dependencies, and create the .env file with a new app key.
```
git clone https://github.com/SmartCampusUWindsor/smartcampus-api.git
cd smartcampus-api
composer post-clone
```

## 6. Set up MySQL database
Depending on whether you are using XAMPP or MySQL server directly:
### XAMPP: 
1. Start Apache and MySQL servers. 
2. Go to "Admin" for MySQL to open the control panel.

[[images/xampp_mysql.png]]

3. Once in phpMyAdmin, create a database for the app.

### MySQL: 
Create the database with the following commands:
```
mysql -u $username -p;
CREATE DATABASE smartcampus_db;
```

Place credentials for the new database in `smartcampus-api/.env` (XAMPP defaults to user:root, password:null like below):
```
DB_HOST=localhost
DB_DATABASE=smartcampus
DB_USERNAME=root
DB_PASSWORD=
```

Create tables:
```
php artisan migrate
```

Seed with mock data (optional, for testing):
```
php artisan db:seed
```

## 7. Start development server

```
php artisan serve
```

## 8. Making requests

Use curl/[Postman](https://www.getpostman.com/) to make requests to localhost:8000/api

```
curl -H "Content-Type: application/json" \
     -X POST \
     -d '{"username": "zachshaver",email":"zach@uwindsor.ca","password":"password1234"}' \
     http://localhost:8000/api/user/register
```

## 9. You're all set up!

# Setting up a production server (optional)

If you wish to serve with Apache (to emulate production environment), it uses `DocumentRoot` and `Directory` fields in httpd.conf file. Usually these point locations like `/var/www/html` or `/xampp/htdocs`. Here's a few ways to set up your environment to work with Apache - all assume `/var/www/html` as Apache root:

### Point Apache to the location of the repo:
Open httpd.conf (XAMP: "Config" for Apache.)
 
[[images/xampp_apacheconfig.png]]

Find and change DocumentRoot and Directory to the path for the cloned repo's "public_html" folder
```
DocumentRoot "/path/to/smartcampus-api/public_html"
<Directory "/path/to/smartcampus-api/public_html">
```