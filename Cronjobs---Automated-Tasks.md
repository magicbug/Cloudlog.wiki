We recommend the following cronjobs be setup for Cloudlog

```bash
0 0 * * * /bin/bash -c "<Full-Path-To-Bash-Script>/cloudlog.sh"
# Only needed if you plan to upload to Clublog
0 */6 * * * curl --silent https://<URL-To-Cloudlog>/index.php/clublog/upload/<username-with-clublog-login> &>/dev/null
# Only include if you plan to upload to QRZ Logbook
0 */6 * * * curl --silent https://<URL-To-Cloudlog>/index.php/qrz/upload/> &>/dev/null
# Update LOTW Users Datbaase
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/lotw/load_users &>/dev/null
# Update Clublog SCP Database File
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/update/update_clublog_scp &>/dev/null
```