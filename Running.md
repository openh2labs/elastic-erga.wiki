# Running elastic-erga via Docker Compose

## Requirements
* Install the [Docker Toolbox](https://www.docker.com/products/docker-toolbox), if you don't already have it

## Instructions

* Start a 'Docker Quickstart Terminal' session
* Take note of the IP of your docker machine (displayed in your session at startup)
* From the root level of the elastic-erga repo run 'docker-compose up' to bring up the environment

## Usage

You will now be able to access, at the IP of your docker machine, the web service at port 10080, mysql at 13306 and elasticsearch at 19200.