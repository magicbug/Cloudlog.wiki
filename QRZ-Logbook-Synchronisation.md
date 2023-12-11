> Note this feature requires a paid subscription to QRZ.

Cloudlog allows QRZ Logbook QSO push, this allows you to send any QSOs logged to the third party service. Setup of this feature is simple.

When creating or editing the Station Profile there is a field for the QRZ Logbook API once this is provided when you Add/Edit a QSO this information will be forwarded to QRZ Logbooks API

Tips

* If you don't know your QRZ Logbook API it can be found at [https://logbook.qrz.com/logbook](https://logbook.qrz.com/logbook)


## Batch Uploading

You can run batch uploading to QRZ, this is useful in case of instances where QRZ.com is down or you have edited a QSO these are uploaded with this process. If you have enabled "Realtime-Upload" at Station-Locations, this one isn't needed. If not enabled, please set it to maximum every hour, like in this example:

```bash
30 */1 * * * curl --silent https://<url-and-path-to-cloudlog>/index.php/qrz/upload/  &>/dev/null
```

## Mark QSOs as uploaded
Under ADIF Import / Export you can mark your QSOs uploaded if they are already uploaded to the QRZ Logbook.