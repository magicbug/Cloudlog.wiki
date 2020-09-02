## Background Processes

Uploading to Logbook of the World is done by firing off the PHP script that reads all the Station Profiles and looks for matches in certificates, its not recommended to run this script in real-time, this adds unnecessary pressure on LoTW's servers so I'd suggest every hour or two.

```bash
0 */1 * * * curl --silent <URL-To-Cloudlog->/index.php/lotw/lotw_upload &>/dev/null
```

## United States of America Users

* Station Profile County must be exactly as LoTW would set it for example state **OR** and county **Deschutes**

## Currently not supported station profile fields

* Canadian counties/states
* Parks on the Air
* Need to write some code to make sure all satellite names are LoTW safe (most are)