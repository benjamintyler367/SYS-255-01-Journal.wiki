In this lab we got our working environment setup for SYS-255-01. This included getting Pfsense firewall running and getting admin accounts setup on our Windows VM. We also got the two VMs "wired together" using network adapters in Vsphere 


# How to setup Pfsense

1. Access the Pfsense server (fw01-SYS-255-01-firstname.lastname)
2. Scroll down to VM Hardware and click edit. 
3. Add a network adapter, set network adapter 1 to your WAN and network adapter 2 to the LAN. 
4. Power on and login to Pfsense. 
5. Gather the mac addresses of your 2 network adapters in your VM. 
6. Select option 1 in your VM, assign interfaces.
7. Dont configure the VLANs and set WAN to em0 and LAN to em1.
8. Select option 2 in the menu to set the interface IP.
* Select 1 again to pick the WAN interface
* Do not use DHCP for the WAN IPv4 address
* You are using a 24 bit subnet mask, 255.255.255.0
* Set the WAN to the upstream gateway, 10.0.17.2.
* Use the gateway as your IPv4 name server as well
* We will not be using IPv6, respond no when asked about DHCP.
* Press <ENTER> to bypass IPv6 configuration
* When asked about HTTP for the GUI, respond no (we want to use secure https)
9. Select option 2 in the menu to set the other interfaces IP.
* Select 2 to pick the LAN interface
* We are not using DHCP
* Your LAN IP Address is 10.0.5.2. 
* You are using a 24 bit subnet mask
* You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
* No DHCP
* Press <ENTER> to bypass IPv6 configuration
* Do not enable a LAN DHCP Server
* Do not revert to HTTP



# Setting up the Windows VM

1. Set your LAN for the Windows machine. 
2. Set your computers hostname:
* Open File Explorer
* Right-click on “This PC”
* Click “Properties”
* Click on “Change Settings”
* Click “Change” next to “To rename this computer…”
* Then type: wks01-yourfirstname
* Check “firstname” to your real first name.
3. Set a new admin account for the VM
4. You should be able to go into command prompt and run `whoami` and it should output NameOfVM\NameOfAdminAccount 
5. Run `hostname` and it should output the NameOfVM
6. Set the network configuration to this:
* IP address:
> * 10.0.5.100
* Subnet mask:
> * 255.255.255.0
* Default Gateway:
> * 10.0.5.2
* Preferred DNS server: 
> * 10.0.5.2



# Firewall GUI Configuration

1. Access the firewall from your VM by putting the firewalls LAN IP address in the search bar. 
2. Login using the provided password and start the setup wizard.
3. Select these options in the setup wizard. 
* System Wizard: General Information
> * Hostname: fw1-yourfirstname
> * Domain: yourfirstname.local
> * Primary DNS: 8.8.8.8
> * Secondary DNS: 1.1.1.1
* System Wizard:  Configure WAN Interface
> * RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
* System / User Manager:  Set Root Password
> * Up to you. If you set it, then you need to remember it!



# Final Testing Steps

1. Go back into the VM that the firewall is hosted on, go into the shell and run `ping -c 1 google.com` to check that it is connected to the internet. 
2. Go back into the Windows VM, go into the command prompt and run `ping -n 1 google.com` to check that it is connected to the internet. And/also go into the browser and try to connect to a website like google.com to check the connection. 

# Conclusion
In this lab I learned how to use Pfsense firewall, how to configure virtual hardware, prefixes to the `ping` command to limit the amount of packets sent and how to configure network in Windows. I liked this lab I learned a lot and it was enjoyable.







**Links to Differnt Parts of the Page**
[[# How to setup Pfsense]]
[[Setting up the Windows VM]]
[[Firewall GUI Configuration]]
[[Final Testing Steps]]
[[Conclusion]]
