# Lab Overview 
In this lab we will be setting up DHCP. DHCP servers automatically assign IP addresses to devices, this allows you to save time when configuring an organizations infrastructure. Here is a [link](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) for more in depth info about how DCHP works and what it is. 

# Prerequisites
Install PuTTY if SSH is bugging out. But if SSH is working fine just use that and SSH in into your DHCP server from your active directory server.

# Install your DHCP services
1. Enter `sudo yum update -y`
2. Enter `sudo yum install dhcp-server` the lab is so old that the package name has changed from `dhcp` to `dhcp-server`.


