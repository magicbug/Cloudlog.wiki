> This is always changing

### Clublog
 
Batch uploading is possible you must have everything set in your profile but the cron example below will get you up and running. [Clublog Wiki Page](https://github.com/magicbug/Cloudlog/wiki/Clublog-Upload)

`0 */6 * * * curl --silent https://<url-and-path-to-cloudlog>/index.php/clublog/upload/<username> &>/dev/null`