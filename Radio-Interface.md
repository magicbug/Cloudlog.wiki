![](https://www.magicbug.co.uk/wp-content/uploads/2020/05/cloudlog-radios.png)

The Radio Interface area of Cloudlog allows you to control radios which are available within the Radio dropdown, at any time you can delete a radio if you no longer require it.

It's possible to interface Cloudlog to amateur radio equipment via external APIs at the moment this is possible using the following tools.

These third-party tools require API keys which can be generated from _**Admin -> API**_

## CAT Control

Cloudlog supports pushing radio information just like you would with a desktop operating system this is via a desktop app called [CloudlogCAT](https://github.com/magicbug/CloudlogCAT/releases) This application uses Omni-Rig thus supports most of the radios on the market.

Highly recommend checking the [Third Party Tools](https://github.com/magicbug/Cloudlog/wiki/Third-Party-Tools) page on the wiki for a full list of radio interface applications.

### Linux & Mac CAT Control

If you use Linux, Mac or just hate Omni-Rig then Tobias (DL4TMA) has made a script called [cloudlog-rigctl-interface](https://github.com/Manawyrm/cloudlog-rigctl-interface) this interfaces rigctl to Cloudlogs CAT API. This script requires PHP-CLI to be installed.  If you would like a pure Bash version, Tony (G0WFV) has you covered with [CloudlogBashCat](https://github.com/g0wfv/CloudlogBashCat) which also synchronises Cloudlog with rigctld.

Another tool is [CloudLogCatQt](https://github.com/myzinsky/CloudLogCatQt) created by Matthias (DL9MJ) this cross-platform tool works on Linux, Mac & Windows and provides a GUI tool to interface FlRig to Cloudlog via the API.

## SatPC32 Interface

For AMSAT operators who use SatPC32 we have made it straight forward to present the application to Cloudlog [https://github.com/magicbug/SatPC32-To-Cloudlog/releases/download/3.0/SatPC32.Cloudlog.Interface.zip](https://github.com/magicbug/SatPC32-To-Cloudlog/releases/download/3.0/SatPC32.Cloudlog.Interface.zip) which allows an automatic population of satellite fields, Cloudlog just sees this as another radio interface.

![SatPC32 Connection App](https://www.magicbug.co.uk/wp-content/uploads/2020/05/cloudlog-satpc32-setup.png)

Setup is straightforward just download the application from the link above and run the setup file, once this is done you will be presented with the empty fields.

Fill in the URL to the root folder of your Cloudlog installation and get an API key from the API section (Remember it needs read/write privileges)  copy that into the correct box then press the connect button if all goes well you will see data from SatPC32 below the connection button.

![SatPC32 Connected](https://www.magicbug.co.uk/wp-content/uploads/2020/05/cloudlog-satpc32-running.png)

You can now in the QSO panel select the SatPC32 radio.

### SatPC32 configuration

If you do not use the SatPC32 DDE interface you need to update the DIVOptions.SQF the following works 

```
+ (1)
+ (2)
+ (3)
- (4)
- (5) 
```

## Select the Radio in the QSO Panel

![Radio Dropdown](https://www.magicbug.co.uk/wp-content/uploads/2020/05/cloudlog-radio-dropdown.png)

After configuring the Radio, you need to select what you'd like to use for QSOs, to do this go to the QSO area, then the **Station** tab, then find **Radio** this is a drop-down select menu, select the correct radio then Log a QSO, this option will be set as a cookie and will be remembered in till you unselect it or the cookie expires.