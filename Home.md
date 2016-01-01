# Welcome to the elastic-erga wiki!

This is the home of elastic erga, an open source toolkit for elastic search.

## Homestead VM additional packages

Need to install elastic search server;
you can find a nice tutorial to do this here: https://bosnadev.com/2014/09/12/install-elasticsearch-on-laravel-homestead/

## Upcoming features
* elastic search alerts
* alert dashboard

## Useful links

Tutorial on Laravel and elastic search

http://www.fullstackstanley.com/read/simple-search-with-laravel-and-elasticsearch

## Install 

### Enable the cron for the checks
You only need the following cron to be added to the server the application has been deployed to.


`* * * * * php /path_to_app/artisan schedule:run >> /dev/null 2>&1 `

