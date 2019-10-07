## Download Cloudlog with Git

On the command line run git clone, you may need to rename the file after cloning to make it work on your server but thats your choice.

```bash
git clone https://github.com/magicbug/Cloudlog.git
```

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
* Syncs to Clublog every 6 hours
* Updates the LoTW active user's database table every week.

```bash
0 0 * * * /bin/bash -c "<Full-Path-To-Bash-Script>/cloudlog.sh"
0 */6 * * * curl --silent https://<URL-To-Cloudlog>/index.php/clublog/upload/<username-with-clublog-login> &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/lotw/load_users &>/dev/null
```

