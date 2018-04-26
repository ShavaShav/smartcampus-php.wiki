We are using the University's servers (myWeb) to deploy the back-end. We are choosing this over cloud or dedicated hosting mainly due to budgetary constraints - any other free hosting has severe limitations. Laravel project has been modified to work with shared hosting (public folder is called public_html).

You can test the app locally by running it through Apache, as MyWeb does. See local dev setup guide.

## To deploy:
The following is mostly taken from https://laravel.com/docs/5.2

1. Create a new myweb domain, or use an existing one.
2. Clone a fresh project and checkout release
3. Ensure you have all dependencies, and optimize autoloader: `composer install --optimize-autoloader`
4. Create a new app key locally: `php artisan key:generate`
5. Create a new JWT secret locally: `php artisan jwt:generate`
6. Cache configurations for increased speed: `php artisan config:cache`
7. Set variables in `.env` to production mode, and the database credentials of server:
```
APP_ENV=production
APP_DEBUG=false

DB_HOST=localhost
DB_DATABASE=smartcampus_db
DB_USERNAME=dbuser
DB_PASSWORD=someRandomString
```
8. Upload entire contents of repo to the domain's root.
9. Add the following to `public_html/.htaccess`:
```
RewriteEngine On

# Allow Authorization header
RewriteCond %{HTTP:Authorization} ^(.*)
RewriteRule .* - [e=HTTP_AUTHORIZATION:%1]

# Enable API HTTP verbs for all users
<Limit GET POST PUT DELETE>
  Allow from all
</Limit>
```
10. You should now be able to make requests to server-name.myweb.cs.uwindsor.ca/api
11. Delete your local project

## Known issues

**1. Server will stop responding after a day or two of inactivity.**

Not sure why this happens. MyWeb seems to be killing our app after a while if no requests are made to it. The band-aid solution is setting up a chronjob on MyWeb that makes a request to the server occasionally like:
```curl http://server-name.myweb.cs.uwindsor.ca/api/events```	