We are using the University's servers (myWeb) to deploy the back-end. We are choosing this over cloud or dedicated hosting mainly due to budgetary constraints - any other free hosting has severe limitations. Laravel project has been modified to work with shared hosting (public folder is called public_html).

You can test the app locally by running it through Apache, as MyWeb does. See local dev setup guide.

## To deploy:
1. Create a new myweb domain, or use an existing one.
1. Create a new app key locally: `php artisan key:generate`
2. Remove the current public_html on the MyWeb server.
3. Upload entire contents of repo to the domain's root, so that our public_html replaces the one we deleted.
4. Create a MySQL database and alter the database credentials in .env to match.
5. You should now be able to make requests to server-name.myweb.cs.uwindsor.ca/api

## Known issues

**1. Server will stop responding after a day or two of inactivity.**

Not sure why this happens. MyWeb seems to be killing our app after a while if no requests are made to it. The band-aid solution is setting up a chronjob on MyWeb that makes a request to the server occasionally like:
```curl http://server-name.myweb.cs.uwindsor.ca/api/events```	