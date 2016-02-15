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

## Enable the scheduler

You only need the following cron to be added to the server the application has been deployed to.

`* * * * * php /path_to_app/artisan schedule:run >> /dev/null 2>&1`

## create a .env file within htdocs

`APP_ENV=local`

`APP_DEBUG=true`

`DB_HOST=localhost`

`DB_DATABASE=elastic-erga`

`DB_USERNAME=homestead`

`DB_PASSWORD=secret`

`MAIL_DRIVER=log`

`MAIL_HOST=smtp.mailgun.org`

`MAIL_USERNAME=postmaster@yourdomain.com`

`MAIL_PASSWORD=43wgc2rwefsd3ewqdfscxfvwsdc`

`MAIL_PORT=587`

`MAIL_ENCRYPTION=null`

