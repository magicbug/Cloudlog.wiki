You can install Cloudlog on a **windows PC acting as a server** to use it locally (on the same computer) or externally from another device. If you are going to use it externally you need to be familiar with TCP/IP, Ports, and everything related with servers (not an easy job). But to be used locally is not complicated, just following these instructions you should do it.

### **_First step_: Download and Install WAMP:** 
 There are lots of tutorials on Internet, such as [https://www.developerdrive.com/installing-and-configuring-a-wamp-server-on-your-computer/](https://www.developerdrive.com/installing-and-configuring-a-wamp-server-on-your-computer/). Is basically like another windows software, download the installer and run it. In the same process Apache, MySQL and PHP are going to be installed on your computer.

### WAMP Download:

![image](https://github.com/user-attachments/assets/0f90aec6-a6b1-4170-902c-0a913bdc5182)

![image](https://github.com/user-attachments/assets/39398656-b9ef-41f8-b68b-502c4aa07d34)

![image](https://github.com/user-attachments/assets/54c18939-9acf-4eba-8482-78fca05a284c)

![image](https://github.com/user-attachments/assets/1fe191f6-8238-4b06-81be-6c03ef406c5d)

### WAMP Installation:

![image](https://github.com/user-attachments/assets/ec9ae31b-6699-458d-9d73-975b121540ef)

![image](https://github.com/user-attachments/assets/5e413356-46d4-4c5f-99f3-4c8ad5a9ff42)

![image](https://github.com/user-attachments/assets/23b54ed9-64b4-4e3a-8585-38f9b443c479)

![image](https://github.com/user-attachments/assets/c521c00b-6520-4bcd-a63c-7cbb0e39489e)

![image](https://github.com/user-attachments/assets/eea84888-2c9c-415f-8789-66b249fd5915)

![image](https://github.com/user-attachments/assets/39e055cc-c613-4ebf-8939-94687644fdd4)

![image](https://github.com/user-attachments/assets/dd0ca0ed-5ab3-4899-96f5-12b08f2b8d98)

![image](https://github.com/user-attachments/assets/28f64be6-bb18-4d45-8b52-70376bde58b2)


After WAMP installation, you are going to have a "WAMP64" folder in your server hard-drive and inside this one another folder called "WWW" 

![image](https://github.com/user-attachments/assets/cf641ba5-4185-4e2c-a3fc-535368cb1d88)



***


### **_Second step_: Download and install Git** from [http://git-scm.com/download/win](hhttps://iplogger.org/2ABLF7) as a normal windows software.

![image](https://github.com/user-attachments/assets/7fe5e155-2cd5-4cc1-8e89-812e45ec95ea)

![image](https://github.com/user-attachments/assets/0ff45be8-e96e-494d-be57-4e3df83ee333)

![image](https://github.com/user-attachments/assets/ec25f093-64eb-4a79-ae02-5b30e980d5f3)

Running the installer:

![image](https://github.com/user-attachments/assets/7ab769dd-8ce0-4fee-9acd-85658495b58b)

![image](https://github.com/user-attachments/assets/c359d587-7bd6-4a4c-95ea-9ea8d3fcd452)

Continue the installation clicking "Next" on every window until the end:

![image](https://github.com/user-attachments/assets/8c523d8f-dc22-4c87-aff8-5e234a9cf922)



***


### _**Third step**_: Using Git CMD (command line similar to MS-DOS) to download Cloudlog code: 

With a Right-clic over the empty space inside www folder, select "Open Git Bash here":

![image](https://github.com/user-attachments/assets/a17a38f2-04d3-4c14-a289-edf51762272b)

Type: **git clone https://github.com/magicbug/Cloudlog.git** and hit Enter:

![image](https://github.com/user-attachments/assets/8c9e06b5-f2d7-41c2-9e81-6b37e94a4793)

![image](https://github.com/user-attachments/assets/56c4b165-8354-4b48-8364-1c7fb0f5703c)

Once it's done, you can close the Git Bash window. 

If everything is ok, you should have a folder named Cloudlog with this route _**C:\wamp64\www\cloudlog**_. Inside this folder you should have the cloudlog files and folders cloned from github.

![image](https://github.com/user-attachments/assets/bdbb5fa5-b4a7-463c-ada0-9b99ecce790b)

![image](https://github.com/user-attachments/assets/dfc55c72-abad-4771-8f45-e9866d90d346)



***


### _**Forth step**_: Create Database and User using MySQL: 

Is also necessary to create an empty database in MySQL (installed with WAMP). Cloudlog will use this database to save all the data displayed in the application. 

First, run wampserver clicking on the Wampserver64 icon visible on your desktop:

![image](https://github.com/user-attachments/assets/ecd9c0ec-e260-43a0-8405-b287a18062ff)

and you will see this message:

![image](https://github.com/user-attachments/assets/0ff7c7ea-7c8d-4d03-a077-2832a0463f1a)

When that message dissapears, wampserver is already started and running. Using the WAMP menu, you can access to phpMyAdmin and create that database. Clicking with left button on WAMP green icon:

![image](https://github.com/user-attachments/assets/7542404f-81c4-4e8e-8213-447463c2d797)

Go to "Your VirtualHosts" and clic on "localhost":

![image](https://github.com/user-attachments/assets/aa5c4bc4-434e-400e-871a-3845a2950807)

Web browser will be open automatically showing the wampserver page. In this page, clic on "PhpMyAdmin 5.2.1":

![image](https://github.com/user-attachments/assets/b6646acf-0639-448a-8a7e-a79057e48289)

![image](https://github.com/user-attachments/assets/84605d2b-6d1a-4fb0-87da-7e2c8c2d70cb)

You should login with user "root" and nothing as password. **Just clic on "Start Session"** and you will be inside MySQL where you have to create an empty database. Clicking on "DataBases", you have to enter a name for your database (your callsign for example):

![image](https://github.com/user-attachments/assets/7fe3131b-c964-4482-a6e4-a4bf5e7f6cfe)

![image](https://github.com/user-attachments/assets/94524130-30a6-48b8-9255-c09ede1ac1c3)

![image](https://github.com/user-attachments/assets/754a7ac9-d23f-4c47-9713-37749eb5046d)

You will see your new empty database created:

![image](https://github.com/user-attachments/assets/580c9ec4-30cd-4f0a-8414-b4042c6e96a4)

It's also necessary to create the cloudlog default user. Clic on "Privileges":

![image](https://github.com/user-attachments/assets/cbd8f41b-a903-4da6-b1c9-653aaba0fd9f)

Add user account:

![image](https://github.com/user-attachments/assets/c4c97466-b34a-4c39-8749-6a25fc2d3475)

The default user for Cloudlog is User: m0abc and password: demo (password has to be entered two times in "Password" and "Re-type") and clic on "Check all"

![image](https://github.com/user-attachments/assets/9b344336-99d9-4ba3-8831-34498e86ae18)

Scroll down up to "Go" button and clic on it:

![image](https://github.com/user-attachments/assets/3cbdce4c-ef4f-40e9-b219-4802c3511a89)

After that, you can close phpMyAdmin.

***


### _**Fifth step**_: Cloudlog Install:

Now, open a new page on your web browser and type "**localhost/cloudlog/install**" and you will see the Cloudlog Install page:

![image](https://github.com/user-attachments/assets/3a868f26-6d8b-4d71-9654-9c4478093308)

You just have to enter the DataBase name previously created in MySQL (in my case "ea5wa") and clic on "Install" button:

![image](https://github.com/user-attachments/assets/ef857269-ed00-403c-aeb4-713a1890a51b)

At the end you are going to have this message, but don't worry...

![image](https://github.com/user-attachments/assets/8f6770a7-c24f-4e34-a7b9-72ab3945d6fd)

Hit on F5 key on your keyboard (to reload the page) and you will see your Login to Cloudlog page. **First time you have to enter with the user "m0abc" and password "demo"**. Clic on "Login ->" button

![image](https://github.com/user-attachments/assets/34e4134d-f813-4eda-8136-c98640eb9830)

And now, you are inside Cloudlog

![image](https://github.com/user-attachments/assets/2798ec5c-6f30-4a32-b975-ffb19db003e8)

Next step is to **modify the Administrator user** changing the data from m0abc to yours. Clic on "**m0abc**" and then "**Account**" you are going to see the "**General Information**" tab. Here you should enter your personal data and save the changes using the lower button "**Save Account**".

And then you can Logout and Login again with your callsign and password

![image](https://github.com/user-attachments/assets/5e7053f3-318a-4357-8316-20d54b951405)

After the first login with your credentials you can start using Cloudlog, but first:

* Update Country Files
* Create a Logbook
* Create a Station Location (or several... it depends on your activities) and set it as "Active"

![image](https://github.com/user-attachments/assets/285903d9-f2dc-463a-9bde-4a21d6c146ec)

![image](https://github.com/user-attachments/assets/17adf250-f57f-4794-a4f2-c083deb8b81c)

![image](https://github.com/user-attachments/assets/58739b8a-bcbf-477f-8e02-e81936bd0d81)

![image](https://github.com/user-attachments/assets/53c5f4b5-a416-4a46-8c9d-070d3df978cb)

![image](https://github.com/user-attachments/assets/a2166127-7896-4933-986b-7ade1af57a27)

![image](https://github.com/user-attachments/assets/aadb3503-4b67-4fef-926f-6e69b291035c)

![image](https://github.com/user-attachments/assets/ccdc04bb-8001-4b45-8bed-8ea4774841ba)


When you had finished this steps, with one Station Logbook and at least one Station Location, you can import your qso's using "ADIF import/export".





Everytime you want to get access into your logbook you just have to type "**localhost/cloudlog**" in your web browser:

![image](https://github.com/user-attachments/assets/1bc0f75c-1f88-4b2c-9981-3db898ad35f2)



***

If you want to access to your cloudlog from everywhere, **out from your local network, you need to open port 80 on your router and a fix IP or a Hostname**. Look at you router user manual to open it. Also, in that case, you will need to know your network external IP (Public IP) or use a hostname provider service like no-ip (free) or dyndns (license).  

Also you need to configure your Apache server to allow access from everywhere... Is not a job for newbies.

If you need this functionality I suggest you to pay 4 pounds/month using the "[Subscription Button](https://www.magicbug.co.uk/cloudlog/#subscription)" on the cloudlog webpage 

https://www.magicbug.co.uk/cloudlog/ 





***
