# Welcome to the elastic-erga wiki!

This is the home of elastic erga, an open source toolkit for elastic search written in PHP laravel framework. The current focus is in providing a basic open source elastic search alerting tool based on saved searches.

## Current features
* configurable elastic search host, index, document type per alert monitor setup
* Checks an index for a particular search and will alert if a particular threshold is exceeded either as absolute number or percentage of the total results (the total is setup as a separate query). Can also check if a particular search is returning zero results and alert.
* sends an email alert based on an elastic search query which can be based on number of results exceeding a threshold (percentage or absolute) or no results found.
* elastic search alerts are managed via a web interface.
* elastic search data for the checks can be pushed to librato for dashboard building/analysis
* email notifications for conditions monitored in place (smtp)
* supports Librato annotations when an alert is fired

## Upcoming features
* alert dashboard
* users


