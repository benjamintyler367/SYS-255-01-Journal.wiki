# Overview
In this lab we will be securing SSH, setting up web01, installing httpd, configuring it and joining web01 to the AD domain.

## Disable root login
1. Go into your box and go into /etc/ssh/sshd_config and disable PermitRootLogin

## Create a new privileged user so you can ssh in and still have privileges. 
1. Enter useradd -m -g wheel username.
2. Enter passwd username and set your desired password.
3. Logout of the current account your in and login to the account you just created.

## Configure Networking 
Go into nmtui and confgure your network like this:
![image](https://github.com/user-attachments/assets/9fd94d80-e670-4a8e-b793-06eeb3a90013)
**PUT THE COMPUTER ON THE LAN**

## Joining it to the Domian
1. Run 

`sudo dnf install -y realmd sssd oddjob oddjob-mkhomedir adcli samba-common-tools krb5-workstation`

2. Configure the AD DNS by running:

``sudo nmcli connection modify ens192 ipv4.dns 10.0.5.6``

``sudo nmcli connection down ens192; sudo nmcli connection up ens192``

3. Join the domain by running 

`realm discover benjamin.local`

and 

`sudo realm join benjamin.local --user=Administrator`

4. Check if you joined by running `realm list`

## Add Stuff to the firewall
1. RUN: 

`firewall-cmd --permanent --add-service=https`

`firewall-cmd --reload`



