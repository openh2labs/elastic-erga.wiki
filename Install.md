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

