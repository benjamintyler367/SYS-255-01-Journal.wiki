# Introduction
In this lab we will be configuring our DHCP server which is running Rocky Linux. In this lab we will cover, adding privileged users, network testing, DNS configuration, remote access, how to get around sudo and command history. Before you start ameke sure your VM is on the LAN, not the WAN.

# What is DHCP
DHCP is a network management protocol to automate assigning IP addresses and other needed network parameters. 

# Setting up host-name and IP
1. Enter `nmtui` into the command prompt.
2. Go into edit a connection.
3. Enter your ip address and netmask into the addresses field, enter your gateway into the Gateway field, enter your DIS address into the DNS field and enter your search domain into the Search domains field.
4. Go back to the main page of nmtui.
5. Go into activiate a connection and activate your connection. 
6. Go into Set a system hostname and set your systems hostname. 
7. Press ok to get out of nmtui

# How to add a privileged user:
1. Turn on your machine and login using the provided username and password. 
2. Enter `useradd -m -g wheel username`.
3. Enter `passwd username` and set your desired password. 
4. Logout of the current account your in and login to the account you just created. 

# Add this VM to the DNS
1. Go into your AD vm. 
2. Go into server manager.
3. Go to the DNS tab.
4. Right click on the server and click on DNS manager. 
5. Go into forward lookup zones then yourname.local.
6. Right click below where the items are and click "New Host (A AAA)".
7. Fill in the needed information. 

# Network Test
1. Ping your firewall, AD machine and google.com from your DHCP machine. 
2. If everything goes through your good. 
3. Go to your workstation machine and ping your DHCP machine only using the hostname. 

# SSH
1. To use SSH go into your workstation machine and run the command to SSH into your DHCP machine, mine was: `ssh benjamin@dhcp01-benjamin` 
2. If its your first time connecting it will ask you to authenticate, authenticate by entering yes when prompted to. 
3. Login using your password when prompted to. 
4 You should be in your machine now. 

# Command History
1. To access command history enter `history | head -n 10` this shows the last 10 commands entered. 













