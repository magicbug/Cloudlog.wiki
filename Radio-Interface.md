It's possible to interface Cloudlog to amateur radio equipment via external APIs at the moment this is possible using the following tools.

These third-party tools require API keys which can be generated from _**Admin -> API**_

## CAT Control

Cloudlog supports pushing radio information just like you would with a desktop operating system this is via a desktop app called [CloudlogCAT](https://github.com/magicbug/CloudlogCAT/releases) This application uses Omni-Rig thus supports most of the radios on the market.

If you use Linux, Mac or just hate Omni-Rig then Tobias (DL4TMA) has made a script called [cloudlog-rigctl-interface](https://github.com/Manawyrm/cloudlog-rigctl-interface) this interfaces rigctl to Cloudlogs CAT API. This script requires PHP-CLI to be installed.  If you would like a pure Bash version, Tony (G0WFV) has you covered with [CloudlogBashCat](https://github.com/g0wfv/CloudlogBashCat) which also synchronises Cloudlog with rigctld.

## SatPC32 Interface

If you are into satellite operations you can interface SatPC32 to Cloudlog [SatPC32 to Cloud Interface](https://github.com/magicbug/SatPC32-To-Cloudlog) which allows an automatic population of satellite fields, Cloudlog just sees this as another radio interface.

## Select the Radio in the QSO Panel

After configuring the Radio, you need to select what you'd like to use for QSOs, to do this go to the QSO area, then the **Station** tab, then find **Radio** this is a drop-down select menu, select the correct radio then Log a QSO, this option will be set as a cookie and will be remembered in till you unselect it or the cookie expires.