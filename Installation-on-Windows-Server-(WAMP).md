You can also install Cloudlog on a windows PC acting as a server. I use my remote shack pc that is always running.

First step: Download and Install WAMP. There is a lot of tutorials on Internet, such as [https://www.developerdrive.com/installing-and-configuring-a-wamp-server-on-your-computer/](https://www.developerdrive.com/installing-and-configuring-a-wamp-server-on-your-computer/) If you want to use it from everywhere, you need to open port 80 on your router. Look at you router user manual to open it.

Second step: Download Cloudlog-master.zip from github, extract it and paste it on your www folder (inside the wamp folder).

Third step: Install Cloudlog and when installation is finished, remove (or rename) "install" folder. To install Cloudlog you need to run the install wizard, opening **your-url-to-cloudlog/install** and follow the instructions.

When you have completed the install wizard, you can open your Cloudlog using the demo acount (m0abc/demo) and do the following:

* Create a new admin account (Admin Dropdown) and delete the demo account (m0abc)
* Create a station profile (Admin Dropdown) and set it as active (Don't forget it)
* Update Country Files (Admin Dropdown)

When you had finished this steps, you can import your qso's using "ADIF import/export" but, be careful and take first a look at your adif file (using Notepad or Notepad++) and remove all the information you have on the first lines, until the line beginning with "<PROGRAMID:5>"