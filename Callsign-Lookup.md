Callsign lookup is supported using the HamQTH (Free) or QRZ XML Subscription service (Paid).

## Setup

### QRZ
If you have purchased a QRZ XML Subscription you can configure Cloudlog to use it by doing the following

In ``/application/config/config.php`` update the following

``$config['callbook'] = "qrz"; // Make sure this is QRZ``

``$config['qrz_username'] = "";``

``$config['qrz_password'] = "";``

The username and password are the ones you use to login to QRZ.

# HamQTH
If you want to use HamQTH you need to configure the following items

In ``/application/config/config.php`` update the following

``$config['callbook'] = "hamqth"; // Make sure this is hamqth``

``$config['hamqth_username'] = "";``

``$config['hamqth_password'] = "";``

The username and password are the ones you use to login to hamqth.