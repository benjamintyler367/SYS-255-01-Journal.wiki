# Lab Overview 
In this lab we will be setting up DHCP. DHCP servers automatically assign IP addresses to devices, this allows you to save time when configuring an organizations infrastructure. Here is a [link](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) for more in depth info about how DCHP works and what it is. 

# Prerequisites
Install PuTTY if SSH is bugging out. But if SSH is working fine just use that and SSH in into your DHCP server from your active directory server.

# Install your DHCP services
1. Enter `sudo yum update -y`
2. Enter `sudo yum install dhcp-server` the lab is so old that the package name has changed from `dhcp` to `dhcp-server`.

# Configure DHCP 
1. Enter `sudo -i` to go into your sudoers profile.
2. Enter `vi /etc/dhcp/dhcpd.conf` to get into your DHCP configuration file so that you can configure your server. 
3. In that file enter this: 

![image](https://github.com/user-attachments/assets/6204d715-83f6-4e68-9697-d8011f3e2d3b)

4. After your done with your changes save and quit. 
5. Start DHCP services by entering `sudo systemctl start dhcpd`.
6. Enable it to start on startup by entering `sudo systemctl enable dhcpd`.
7. To check if `dhcpd` is running right enter `sudo systemctl status dhcpd`. 

# Firewall Configuration 
1. Enter `firewall-cmd --list-all` to see what services are already whitelisted. 
2. Enter `firewall-cmd --add-service=dhcp --permanent` to whitelist the service for your firewall. 
3. Enter `firewall-cmd --reload` to reload the firewall so the changes can be applied. 
4. Enter `firewall-cmd --list-all` to see if the changes you made were applied to the firewall. 

# Windows 10 DHCP Client 
1. Go into WkS01 and reconfigure IPv4 (TCP/IPv4) Properties by going into Ethernet0 2 Status, then Ethernet0 2 Properties and then IPv4 (TCP/IPv4) Properties. Set it to obtain an IP address automatically and obtain the DNS server address automatically. 
2. Then do `ipconfig /all` in PowerShell to see if you're connected to the DHCP server whose address is 10.0.5.3. 

# Change DHCP Lease Time
1. Go into the `dhcp.conf` file and add:

`default-lease-time 3600;`

`max-lease-time 14400;`

Right after the things we added earlier but still inside the curly bracket. 




