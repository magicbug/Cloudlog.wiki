## Server Requirements

Your server setup is largely up to you and one element that you need to support yourself, however, Cloudlog needs:

* PHP 7 or later
* Following Modules: php-curl, php-mbstrings, php-mysql, php-xml, php-openssl

For example, on an Ubuntu or Debian system, you can use:

```sudo apt-get install php7.0 php7.0-curl php7.0-mysql php7.0-mbstring php7.0-xml php7.0-openssl```

If your distro supports a later version of PHP, you should use the highest version number available. This may be as simple as using php7.3 instead of 7.0, above (for example).

## Download Cloudlog with Git

On the command line, you need to run `git clone` to fetch the latest build of Cloudlog. You may need to rename the file after cloning to make it work on your server, but that's your choice.

```bash
git clone https://github.com/magicbug/Cloudlog.git
```
## Run the Install Wizard

You need to run the install wizard. At this point, please open `<url-to-cloudlog>/install` and follow the guide.

When you have completed the install wizard, do the following:

* Create a new admin account (Admin Dropdown) and delete the demo account
* Update Country Files (Admin Dropdown)
* Create a station profile (Admin Dropdown) and set it as active

* If you want to know if the person you're working uses LoTW, run: `https://<URL-To-Cloudlog>/index.php/lotw/load_users`. This is the initial run, but we'll run this every week from cron momentarily.

## Folder Write Privileges

This will depend on your operating system of choice, and with Cloudlog it's your responsibility to handle server tasks. The following folders need to be writable by PHP:

* /application/config/
* /backup/
* /updates/
* /uploads/

For example, use `chmod +wx` on each of the folders, above, using the user account that will be running Cloudlog.

## Create Bash Script

Create a bash file on the command line with `nano cloudlog.sh`, or your preferred editor.

Paste the following into the new file:

```bash
#!/bin/bash
cd <Full-Path-To-Cloudlog-Folder> && git pull
```

The full path should be an absolute path, relative to the root filesystem. Do not enter a relative path here.

Allow the bash file to be executed:

`chmod +x cloudlog.sh`

You can test it with `./cloudlog.sh`

## Create Cronjobs

Run `crontab -e`, then place the items below inside the file. 

```bash
0 0 * * * /bin/bash -c "<Full-Path-To-Bash-Script>/cloudlog.sh"
0 */6 * * * curl --silent https://<URL-To-Cloudlog>/index.php/clublog/upload/<username-with-clublog-login> &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/lotw/load_users &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/update/update_clublog_scp &>/dev/null
*/2 * * * * curl --silent https://<URL-To-Cloudlog>/index.php/qrz/upload/ &>/dev/null
0 */1 * * * curl --silent https://<URL-To-Cloudlog>/index.php/lotw/lotw_upload &>/dev/null
```

These periodic tasks complete the following jobs for Cloudlog:

* Update Cloudlog at midnight every day
* Sync to Clublog every 6 hours (you could reduce this amount of time, but this function is not using Club Log's realtime API, so keep it sensible)
* Update the LoTW active user's database table every week.
* Downloads the Club Log SCP file.

## Callbook Integration

Cloudlog supports two amateur radio callbooks, these being QRZ and HamQTH both setups are similar and require you to edit the `application/config/config.php` file.

Make sure your username and password is the password you use to login to either service.

### QRZ

```php
$config['callbook'] = "qrz";
$config['qrz_username'] = "";
$config['qrz_password'] = "";
```
### HamQTH

```php
$config['callbook'] = "hamqth";
$config['hamqth_username'] = "";
$config['hamqth_password'] = "";
```
You can find more information on callbook integration at [https://github.com/magicbug/Cloudlog/wiki/Callsign-Lookup](https://github.com/magicbug/Cloudlog/wiki/Callsign-Lookup)