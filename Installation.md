## Server Requirements

* MySQL
* PHP (Modules CURL, JSON, XML)

## Installing on a Raspberry Pi

G7KSE has made an excellent guide on installing Cloudlog on a Raspberry Pi [http://g7kse.co.uk/cloudlog-on-a-rpi-zero-w/](http://g7kse.co.uk/cloudlog-on-a-rpi-zero-w/) if you plan to use this device.

## Downloading the files

We would highly suggest you use Git to download the Cloudlog repository this will allow you to easily update the code base when it is updated.

## Folder Write Privileges

This will depend on your operating system of choice so it's your responsibility to handle server tasks, the following folders need to be writable by PHP

* /applicaton/config/
* /backup/
* /updates/
* /uploads/

## Using the Install Wizard

1. Open the install wizard in your browser e.g. http://yourdomaindomain.com/logger/install

2. Fill out values for the Configuration Settings and Database Settings. In the previous example, Configuration Settings would look like this:

* Directory:  logger
* Website URL: http://www.m3php/logger
* Default Girdsquare: IO91JS

If the installation was successful, you can delete the install directory from your web server.

## Setting up Your Account

1. Log in to your Cloudlog install using the username "m0abc" and password of "demo"

2. Under the Admin menu, select "Users"

3. Click "Add user"

4. Fill out your profile, and click "Submit"

5. On the right side of the menu bar, you can see that you're logged in as M0ABC. Click the drop-down menu and select "Logout"

6. Log in as your new user, and again navigate to the Users page.

7. Click "Delete" on the m0abc user.

## Before Uploading or Adding a QSO

Please run the Admin -> Update Country Files this grabs the latest country files needed to keep your logbook in check with the right information. This data is provided by Clublog.