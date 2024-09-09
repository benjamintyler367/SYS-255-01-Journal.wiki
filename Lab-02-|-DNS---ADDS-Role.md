# Lab Information
In this lab we setup our DNS server on our windows server 2019 box. We also learned how to create domain users and implemented it on our wks01 box. 

# AD (Active Directory)
Active directory is a directory management service made by Microsoft for Windows server 2019. It allows users and databases to connect so that servers and clients can get their work done with no downtime.  

# DNS
A DNS is the phone book of the internet, it stores domain names of websites on the internet. DNS stands for Domain Name System. 

Common DNS Records:
* 1. TXT record: This allows us to put text in our DNS. 
* 1. NS record: Tells the DNS which nameservers should deal with that specific request. 
* 1. CNAME: With CNAME you can point one domain directly into another.
* 1. SRV record: The SRV record shows the location of the server. 
* 1. CAA record: Tells the DNS what specific certificate authorities to use for a certificate. 
* 1. AAAA record: Points to the ipv6 address for a domain. 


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
1. Go back into server manager, go into the AD DS section, right-click on the server named "AD02-Benjamin", select the option "Active directory users and computers". 
2. Go into the domain folder then the users folder and add a new user. 
3. Configure the new user as follows:
> * First Name: benjamin
> * Last Name: tyler
> * Full Name: benjamin tyler (adm)
> * User logon name: benjamin.tyler-adm
4. Set the password, I disabled "User must change password at next logon" just to save a little time. 
5. Right-click on your new user and select add to group. Under "Enter the object names to select" enter "Domain Admins"
6. Create another user but we will not add it to the "Domain Admins" group. Configure this user this way:
> * First Name: benjamin
> * Last Name: tyler
> * Full Name: benjamin tyler
> * User logon name: benjamin.tylerbern

# Wks01 Prep
1. Change the preferred DNS to 10.0.5.5
2. Run the following commands in powershell to check connectivity. 
![wks01 double checks](https://github.com/user-attachments/assets/13986d60-a34c-42dc-a140-d3a65675c469)

# Joining WKS01 to the New Domain
1. To get to the following page go to: control panel -> system and security -> system -> advanced system settings -> computer name -> click change next to rename computer.
2. Change the domain to benjamin
3. Use the username and password for the -adm account we made earlier. 
4. You should be prompted with a welcome to the domain message, restart the box now. 
5. Log back in using your credentials, my username was "benjamin.tyler@benjamin". 



