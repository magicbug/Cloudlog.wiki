## Server Requirements

Your server setup is largely up to you and one element that you need to support yourself however Cloudlog needs

* PHP 7 or later
* Following Modules: php-curl, php-mbstrings, php-xml

## Download Cloudlog with Git

On the command line run git clone, you may need to rename the file after cloning to make it work on your server but thats your choice.

```bash
git clone https://github.com/magicbug/Cloudlog.git
```
## Run the Install Wizard

You need to run the install wizard, at this point `<url-to-cloudlog>/install` and follow the guide.

You need to then do the following

* Create a new admin account (Admin Dropdown) and delete the demo account
* Create a station profile (Admin Dropdown) and set it as active
* Update Country Files (Admin Dropdown)
* If you want to know if the person your working uses LoTW run `https://<URL-To-Cloudlog>/index.php/lotw/load_users` we will later run this every week.

## Folder Write Privileges

This will depend on your operating system of choice so it's your responsibility to handle server tasks, the following folders need to be writable by PHP

* /applicaton/config/
* /backup/
* /updates/
* /uploads/

## Create Bash Script

Create a bash file on the command line with  `nano cloudlog.sh`

```bash
#!/bin/bash
cd <Full-Path-To-Cloudlog-Folder> && git pull
```
Allow the bash file to be executed 

`chmod +x cloudlog.sh`

You can test it with `./cloudlog.sh`

## Create Cronjobs

Run `crontab -e` then place the items below inside the file this does the following.

* Updates Cloudlog at midnight every day
* Syncs to Clublog every 6 hours (You could reduce this amount of time, this function is not using Clublogs realtime API so keep it sensible)
* Updates the LoTW active user's database table every week.

```bash
0 0 * * * /bin/bash -c "<Full-Path-To-Bash-Script>/cloudlog.sh"
0 */6 * * * curl --silent https://<URL-To-Cloudlog>/index.php/clublog/upload/<username-with-clublog-login> &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/lotw/load_users &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/update/dxcc &>/dev/null
```

## Setup Callbooks



