The reason might be one of these:
1. You are running PHP8. Cloudlog is not 100% compatible with PHP8, så you should try 7.x version
2. The migration script has not fired. Try to run https://<URL-To-Cloudlog>/index.php/migrate