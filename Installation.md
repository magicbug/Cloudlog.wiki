> This is still somewhat a work in progress

## Databases

If you already have Ham Radio Deluxe Logbook using MySQL, then you do not need to create a new database but if you don't carry out that task first, then execute all the SQL files in /SQL/ folder. If you have setup the logbook already ignore the log.sql file.

## Config Files

Once you've uploaded the files to your web server, you're going to need to edit some of the Codeigniter configuration files found in /application/config.

Ones we are interested in are:

* config.php
* database.php 

### Config.php

Start by editing the variables at the top and work your way down.

$config['table_name'] - Name of your log SQL Table

$config['locator'] - Default locator we use this for storing a locator against a QSO and working out distances

$config['display_freq'] - Display the ability to log the actual frequency else its just band.

$config['google_maps_api'] - You need to get a Google Maps API key from http://code.google.com/apis/maps/signup.html

$config['base_url'] - Actual URL to the logbook e.g. http://www.m3php.com/logger