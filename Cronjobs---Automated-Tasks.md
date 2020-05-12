We recommend the following cronjobs be setup for Cloudlog

```bash
0 0 * * * /bin/bash -c "<Full-Path-To-Bash-Script>/cloudlog.sh"
0 */6 * * * curl --silent https://<URL-To-Cloudlog>/index.php/clublog/upload/<username-with-clublog-login> &>/dev/null
0 */6 * * * curl --silent https://<URL-To-Cloudlog>/index.php/qrz/upload/> &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/lotw/load_users &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/update/dxcc &>/dev/null
@weekly curl --silent https://<URL-To-Cloudlog>/index.php/update/update_clublog_scp &>/dev/null
```