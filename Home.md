# Welcome to the elastic-erga wiki!

This is the home of elastic erga, an open source toolkit for elastic search written in PHP laravel framework. The current focus is in providing a basic alerting tool based on saved searches.

## Homestead VM additional packages

If you need to install elastic search server, you can find a nice tutorial to do this here: https://bosnadev.com/2014/09/12/install-elasticsearch-on-laravel-homestead/

## Current features
* configurable elastic search host, index, document type per alert monitor setup
* Checks an index for a particular search and will alert if a particular threshold is exceeded either as absolute number or percentage of the total results (the total is setup as a separate query).

## Upcoming features
* alerts for zero results
* email notifications
* alert dashboard

## Useful resources

Tutorial on Laravel and elastic search

http://www.fullstackstanley.com/read/simple-search-with-laravel-and-elasticsearch

## Install 

### Enable the cron for the checks
You only need the following cron to be added to the server the application has been deployed to.


`* * * * * php /path_to_app/artisan schedule:run >> /dev/null 2>&1`

