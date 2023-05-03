The backup section allows you to download copies of your notes and all ADIF entries at the moment, this will be expanded to other features.

You can automate the ADIF backup and the Notes backup. To do it via CRON, you need to make a read-only API key, and provide it.
```bash
# Backup ADIF for all station locations related to API-key (and user), every day at midnight
0 0 * * * curl --silent https://<URL-To-Cloudlog>/index.php/backup/adif/<APIKEY> &>/dev/null

# Backup NOTES for user related to API-key, every day at midnight
0 0 * * * curl --silent https://<URL-To-Cloudlog>/index.php/backup/notes/<APIKEY> &>/dev/null