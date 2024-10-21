# How to do it
1. Go into server manager.
2. Go into file and storage services.
3. Right click on fs01 and do add roles and features and add DHCP services.
4. Install it
5. Right click on fs01 and do add roles and features and add the feature DHCP server tools under remote sever administration tools. 
6. Go into DHCP and double click on ipv4 to set it up, most things are default but the the subnet is /24 and the ip scope is 10.0.5.150-5.175
7. go back on wks01 and set it up so it get Ip addresses from DHCP servers and see if it works by doing  `ipconfig /all`. If it doesn't work do Ip release renew in the command prompt. 