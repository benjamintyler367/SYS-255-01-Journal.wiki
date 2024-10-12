# Overview
Configure our FS01 server (windows server core 2019) to act as a file server. Also connect the fs01 server from ad02 using RSAT and add file services. 

# Initial Setup 
1. Setup your local admin password when prompted. 
2. Use the `sconfig` command to set the ipaddress of the machine. 
3. Select option 8. 
4. Select your network adapter, for me it was option 1. 
5. Select option 1 again, set network adapter addresses. 
6. Select static ip `s`
7. Set the static ip to 10.0.5.8
8. Set the subnet mask to 255.255.255.0
9. Set the default gateway to 10.0.5.2 and go back to the main menu. 
10. Select option 2 and change the computer name to FS01-Benjamin. 
11. Restart the computer when prompted to and then login once restarted. 
12. Go back into your machine and change DNS severs to your DNS (10.0.5.6)
13. Go back into the main menu and select option 1 and join your domain. 

# Use RSAT to Manage FS01 from AD02
1. Go to add roles and features wizard by going into All servers, manage and then add roles and features. 
2. Leave everything as the default except for the features tab, select remote server admin tools, then role admin tools, then file services tools and then file server resource manager tools. 
3. Right click on All Servers and press Add Servers. 
4. Type fs into the name field and your FS01-Benjamin server should pop up. 
5. On AD02 create the following AD structure under SYS255, create a global security group called Sales-Users, create Bob and Alice under that group as standard domain users. 

# Use RSAT to add toFS01 and create a Sales Users share
1. Go into all servers, right click on FS01-BENJAMIN and click add roles and features. 
2. Select File and ISCSI services, file server and file server resource manager. Install and save. 
3. 


