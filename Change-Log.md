Change Log reflects changes which might be of interest or will require you to make changes to an active install of Cloudlog

Date: 25/02/2019
* Frequency changed to bigint (https://github.com/magicbug/Cloudlog/pull/248) (if your using an old install you need to adjust your database)
* Station Profiles tables missing ID and primary key (https://github.com/magicbug/Cloudlog/pull/251)
* Changed database to **UTF8mb4**
* Fixed API Test button [https://github.com/magicbug/Cloudlog/pull/254](https://github.com/magicbug/Cloudlog/pull/254)

## MySQL Strange

If you find you get weird SQL errors then you might need to set the following on your MySQL setup `SET @@global.sql_mode= 'NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION';` which seems to resolve the issues.