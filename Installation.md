> This is still somewhat a work in progress

## Server Requirements

* MySQL
* PHP + CURL

## Databases

If you already have Ham Radio Deluxe Logbook using MySQL, then you do not need to create a new database but if you don't carry out that task first, then execute all the SQL files in /SQL/ folder. If you have setup the logbook already ignore the log.sql file.

## Using the Install Wizard

1. Open the install wizard in your browser e.g. http://www.m3php.com/logger/install/

2. Fill out values for the Configuration Settings and Database Settings. In the previous example, Configuration Settings would look like this:
**Directory:** logger
**Website URL:** http://www.m3php/logger
**Default Girdsquare:** IO91JS

If installation was successful, you can delete the install directory from your web server.

## Setting up Your Account

1. Log in to your Cloudlog install using the username "m0abc" and password of "demo"

2. Under the Admin menu, select "Users"

3. Click "Add user"

4. Fill out your profile, and click "Submit"

5. On the right side of the menu bar, you can see that you're logged in as M0ABC. Click the drop-down menu and select "Logout"

6. Log in as your new user, and again navigate to the Users page.

7. Click "Delete" on the m0abc user.

## Before Uploading or Adding a QSO

Please run the "Tools - Update Tools" this grabs the latest country files needed to keep your logbook in check with the right information. This data is provided by Clublog.