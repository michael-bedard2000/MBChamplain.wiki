### Introduction:
Sysadmin & Net Services 1 (SYS-255) is a course that is designed to teach the ins and outs of LAN and System administration of Linux and Windows workstations and servers.

***

### Labs:
Project 01 Virtual Firewall and Windows 10 Configuration - [Instructions](https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit)

Project 02 DNS + ADDS Role - [Instructions](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit#heading=h.oi6vqgacfp4q)

Project 03 Linux Lab - [Instructions](https://docs.google.com/document/d/125Ow1J6dk_h_MnZB4vrpCgLh4LokoBaU-RCKISzvHsY/edit#heading=h.ushyi0xuho4h)

Project 04 DHCP Lab - [Instructions](https://docs.google.com/document/d/1xNNudD7ch0pSXqaX4MQz4uvHGico4nzwpXnDekzWbws/edit#heading=h.jo0guckl3mki)

Project 05 File Permissions - [Instructions](https://docs.google.com/document/d/1shUNa0GhH5Ee-R3Shoi0IouLLZGigb63jaRysuhKMNk/edit)

Project 6 ADDS Lab - [Instructions](https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit#heading=h.o4vpv673fhq)

Project 7 Server Core/Remote Admin Lab - [Instructions](https://docs.google.com/document/d/1IhIrHa8C-i0TBCYNr-SZd7hZsu24WGMEzNHTdxwwRGI/edit)

Project 8 Apache Lab - [Instructions](https://docs.google.com/document/d/1Yf4omb9Pmdcs3XWryZQOPSbHlOEanyYGunWBrC2tSd4/edit#heading=h.v9ld94hqegi)

Project 9 DHCP Down! - [Instructions](https://docs.google.com/document/d/1j-S2e_xc3PnS5tWoPWoPVyI8a6R67q-v5OEOiTrcJ4c/edit)

***

**Project 1**: This project was generally straightforward. The only problem I encountered was failing to save a critical save in my settings (my firewall was not set to LAN, and still set to WAN.) The directions led me through most of the lab and I didn't have any problems finishing the lab after I had solved the problem.

***

**Project 2**: All of the things we worked with in this lab was new to me, and it was interesting to learn about the process of setting up the server and the new users. I didn't run into any problems through this lab, so it was a breeze to finish and I am happy that I was able to get through it without any problems.

***

**Project 3**:
cd: This command is very useful, and not just for moving from one directory to another, but to flip from one side of a file system all the way to the other if you know what you are doing. Using .. after cd causes you to move up a directory, and is very useful for relative pathing around your Linux system. It can also be used on absolute pathing, but it does not matter much in that instance, because you are just switching up another directory while on the path to another.

mkdir: This command has many uses, as it can make permanent or temporary changes to the file system of a Linux machine. If the active user needs a temporary place to store some files, or a point to mount a drive they can create that folder, and then remove it when it is no longer required. This command is also very important for setting up a file structure in your Linux machine, as you can modify where file paths lead.

ls: This command is very useful for listing the contents of a directory, to find out what exactly is inside of the directory. With the correct modifiers to the command, you can also view permissions on all of the files, as well as secret files that start with a period.

***

**Project 4**:
DHCP Discovery: The client sounds out the discovery message first to the network using the destination address 255.255.255.255 or a specific broadcast address. If the client is set up to the same network the server may grant the request.

DHCP Request: This is the third message sent in the DHCP DORA protocol after the offer. This message is also sent from the client, and it follows the offer message sent by the server. This message is used to request an IP from the servers, and multiple requests will be taken, but only one IP will be chosen.

DHCP Acknowledgement: This is the final message sent by the server to the client. This has the server sending a packet to the client with the lease duration and any configuration information that the client might have requested.

***

**Project 5**: Below I will list the commands to create groups, add members to groups, and modify the rwx permissions of a file:
groupadd: This command is used to create a group in bash. Example: (sudo groupadd test) would add a group named test.

usermod: For the purpose of this project, we are using the usermod command to add a user to a group. Example: (sudo usermod -aG test michael) This command would add the user michael to the group test, along with any other groups they may be a part of.

chgrp: This command is used to change the group of a file/directory in bash. Example: (sudo chgrp test /test) This would change the group permissions of the /test directory to be that of the test group instead of whatever group owned it before.

chmod: This command is used to change the rwx permissions of a file. Example: (sudo chmod u+rwx,g+rw,o-rwx /test/test.txt) This would change the read-write permissions of the file test.txt to be read/write/execute for the owner, read/write for the group that has access to it and no permissions for anyone outside of the group/user. This command could also be executed as follows (sudo chmod 760 /test/test.txt).

***

**Project 6**: To prepare for the upcoming assessment, I will be reviewing all of the labs that we have done thus far, along with their counterpart homework assignments to make sure I know how to set up the network to the best of my ability. I will re-read through labs and refresh on some of the commands that we will be using for DHCP and SSH.

***

**Project 7**: This is a tutorial on how to map a share to a drive using group policy.

Step 1: Create and name the GPO in the area you want using Group Policy Management.

Step 2: Configure the settings of the GPO under Drive Maps in the User Configuration, Preferences, and Windows Settings folders. 

Step 3: Right-click and add a new Mapped Drive to the Drive Maps in the GPO, changing the location to where you want it to go (\\fs01-michael\sales for our case) and change the drive letter to the desired letter.

Step 4: Next go to the common tab in the wizard and select the targeting button and target the OU that you want to have access to the new mapped drive (Users in SYS-255 for us).

Step 5: Restart the computer and log in as the desired user to see the new mapped drive.

***

**Project 8**: This entry is split into two sections, one part on domain join in Linux and one part on Apache installation and firewall configuration.

_Domain Join on Linux_: To join a domain on Linux you need to run the yum command as follows:

sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

After this command, you run a command to realm join the machine to the domain as follows:

realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local

After this command is run (If it was successful) you should be a part of the domain and be able to login with all of your domain accounts on that Linux machine and it should show up in your AD under computers.

_Apache Installation and Firewall Configuration_: To install an apache web server and get it up and running the following commands must be run in the following order:

sudo yum install httpd

systemctl start httpd

ststemctl status httpd

After these commands have been run (as long as no errors have occurred) you should have HTTP up and running and the next thing to do is to allow HTTP and HTTPS through the firewall. The following commands can be used:

sudo firewall-cmd --permanent --add-service=http

sudo firewall-cmd --permanent --add-service=https

sudo firewall-cmd --reload

After this your firewall should allow apache to reach outside of the server it is on and reach the other devices on your LAN in the web browser.

***

**Project 9**: This entry into my tech journal will be about setting up a server on AD as a DHCP server if your current DHCP server goes down or you need one in general.

The first thing you want to do is add roles and features in AD to your AD server itself, adding the DHCP manager feature so that your AD can manage DHCP for servers that are attached to it and gave the proper role.

Next, you will want to add roles and features to your desired server (fs01-michael in this case) and add the DHCP server role to it.

Once that has run, it will ask you for user credentials to validate the server so it can be used for DHCP (If the server is already validated, this step will say it failed, but you will still be able to set up your DHCP on that server).

Next step is to open DHCP manager for your server that you just installed DHCP on and navigate to the IPV4 section, which will need a new scope to lease out IP addresses.

The scope setup wizard will do most of the work for you, and all you need to do is apply the ranges and name of the scope (More important if there is multiple subnets on a network that all have their own scope).

**Note: At the end of the wizard, it will ask for you to activate some options, and answering yes will fast track you to the end of this process, as it configures DNS and Default Gateway in the wizard. DO NOT FORGET TO INPUT THE DEFAULT GATEWAY AND DNS SERVER OR YOUR SYSTEM WILL NOT CONNECT TO THE INTERNET.**

After your scope is set up with DNS and Default Gateway, you can now activate the scope and restart the PC's that should fall under the scope, deploying their new IP address to them. And then you are all done (barring any errors in the process. Google is your friend, not your foe).