# Prerequisites
* Make sure your workstation can ping an address like Champlain.edu or google.com via the default gateway, which is the firewall we set up previously. 

# Windows Server 2019 configuration. 
1. Connect your VM to the LAN via the edit VM hardware tab, change the setting of network adapter 1. 
2. login and configure your network to this: 
> * IP Address:  10.0.5.5
> * Netmask: 255.255.255.0
> * Gateway 10.0.5.2 (Make sure fw01 is running).
> * DNS 10.0.5.2
3. Ping 8.8.8.8 to test connectivity
4. Make sure your server manager app looks like this:
![windows server configuration example](https://github.com/user-attachments/assets/ac2214f9-2e92-42ae-984e-0ae5bc3fb232)
5. Go into the command prompt and run `whoami` if the name is incorrect change it in the about section of settings. 

# Installing the ADDS role.
1. Click on add roles and features under manage in server manager. 
2. Add active directory domain services on the screen where that option is featured. Otherwise that use only default options. 

# Promotion
1. After installing the ADDS role you'll see a warning flag in the top left corner of the server manager, click on this and click "promote this server to a domain controller." 
2. Click the option "add new forest" and put benjamin.local into the "root domain name" field. 
3. Make a DSRM where you are prompted to do so. 
4. Under DNS options leave the box NOT-checked. 
5. Leave all options as defaults and install. 
6. The computer restart will take too long. 

# Adding a DNS Record
1. Go to sever manager and go to DNS.
2. Click on the only option under servers and select "DNS Manager"
3. DNS -> AD02-Benjamin -> Forward lookup zones -> Benjamin.local, right click on Benjamin.local and click the first new host option. 
4. Set this to your firewall, here are the options I used:
> * Name: fw01-benjamin
> * FQDN: fw01-benjamin.benjamin.local.
> * IP Address: 10.0.5.2
5. Right click on reverse lookup zones and create a new on, all settings are default asside from the section where you need to enter a network ID, enter 10.0.5.
6. Go back up to benjamin.local, right click on fw01-benjamin and make sure the "Update associated pointer (PTR) record" box is checked. 
7. Go back into reverse lookup zones, click on the folder in there, and refresh, there should be 2 new items in there. 

# Create Named Domain Users on ad01
