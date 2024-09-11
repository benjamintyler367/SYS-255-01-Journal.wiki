# Introduction
In this lab we will be configuring our DHCP server which is running Rocky Linux. In this lab we will cover, adding privileged users, network testing, DNS configuration, remote access, how to get around sudo and command history. 

#What is DHCP
DHCP is a network management protocol to automate assigning IP addresses and other needed network parameters. 

#Setting up host-name and IP
1. Enter `nmtui` into the command prompt.
2. Go into edit a connection.
3. Enter your ip address and netmask into the addresses field, enter your gateway into the Gateway field, enter your DIS address into the DNS field and enter your search domain into the Search domains field.
4. Go back to the main page of nmtui.
5. Go into activiate a connection and activate your connection. 
6. Go into Set a system hostname and set your systems hostname. 
7. Press ok to get out of nmtui

# How to add a privileged user:
1. Turn on your machine and login using the provided username and password. 
2. Enter `useradd -m -g wheel **username**`
3. Enter `passwd **username**` and set your desired password. 