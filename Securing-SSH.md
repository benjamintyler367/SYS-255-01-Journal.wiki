# Overview
We will be making sure that root logon will not be permitted on our dhcp-01 server. 

# Steps 
1. Enter `sudo vi /etc/ssh/shhd_config` to enter into the shh config file. 
2. Go to the line that says PermitRootLogon yes and change it to no. 
3. Enter `sudo systemctl restart shhd` 
4. Logout and log back on.