# Installing elastic-erga

## Requirements
* requires apache or nginx for web console
* composer


## deploy elastic-erga code to the server

Deploy the code to your server 

Once deployed go to the htdocs directory and execute composer install 

Configure your secret key in htdocs/config/app.php 

Change directory permissions in htdocs/app/storage so that the web server has write permissions. This is configurable in htdocs/bootstrap/paths.php

Configure your webserver to point to htdocs/public/ 

Check you can now see in your browser the web console

## Enable the cron for the checks

You only need the following cron to be added to the server the application has been deployed to.

`* * * * * php /path_to_app/artisan schedule:run >> /dev/null 2>&1`
