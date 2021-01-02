The WSJT-X software written by K1JT, G4WJS and K9AN is widely used for FT8, FT4, MSK144 and other modes. It can be downloaded from [https://physics.princeton.edu/pulsar/k1jt/wsjtx.html](https://physics.princeton.edu/pulsar/k1jt/wsjtx.html)

Because it logs the contacts you make in both text and ADIF formats on the computer on which WSJT-X is installed, this can be used as a simple means of integrating with Cloudlog.

By default, WSJT-X will save these files in the following folder c:\users\<name>\AppData\Local\WSJT-X

The plain text log file is named WSJTX.LOG and the ADIF file is named WSJTX_LOG.ADI.

You have a variety of options for integrating WSJT-X with Cloudlog and these are outlined in the following sections.

## Manual Integration
At the most basic level of integration, you can grab the ADIF file and upload it into Cloudlog manually from the "ADIF Import/Export" page.

## ADIFPUSH by M0LTE
However, M0LTE has written a file watcher program called adifpush which can be found at [https://github.com/M0LTE/adifpush](https://github.com/M0LTE/adifpush). This software requires .Net 2.1. Installation is well described in M0LTE's instructions. You will need a Cloudlog API key (from Cloudlog's ADMIN/API menu). Once installed, this program will monitor your WSJTX_LOG.ADI file for new contacts and upload them into Cloudlog.

## Do you use JTDX?
There is a variant of WSJT-X called JTDX available at [https://jtdx.tech/en/](https://jtdx.tech/en/). You can still use either Manual Integration or ADIFPUSH methods if you are a JTDX user, however, you will need to look in a different folder as JTDX saves its files in c:\users\<name>\AppData\Local\JTDX rather than c:\users\<name>\AppData\Local\WSJT-X 

In this case, you will need to make a small program change to ADIFPUSH if you are using this method. You'll need to edit program.cs to point at the JTDX directory rather than WSJT-X (take a backup copy, just in case!). Search for WSJT-X and you'll find a line containing 
Environment.SpecialFolder.LocalApplicationData),"WSJT-X","wsjtx_log.adi"

Simply change "WSJT-X" to "JTDX" and save the file. You should not need to recompile the .Net code.

Run ADIFPUSH and you should find it is now pointing at the JTDX AppData directory to find its' version of the wsjt-x.log file
