# Overview
Create an organizational unit in the created domain, create a group policy that enforces various option and apply settings to the groups and computers in the newly created OU. 

# OU Structure Creation 
1. Go into server manager and into Local Server tab. 
2. Click on tools and click on Active directory users and computers.
3. Create an OU called SYS255. 
4. Right click on benjamin.local, click on new and select organizational unit. 
5. Inside of your new SYS255 organizational unit create 3 more called, Accounts, Computers and Groups. 

# Create Users and Groups
1. Create 3 users named Alice, Bob and Charlie in the accounts OU. 
2. Drag Wks01-BENJAMIN from benjamin.local\computers to benjamin.local\computers\SYS255\Computers. 
3. Make a group called custom-desktops under SYS255\Groups, add alice and bob to it. Charlie is not allowed in this group. 
4. Exit out of all that stuff. 

# Group Policy - User
1. Click on tools, then go to Group policy management. 
2. Expand the menus til you get to SYS255 and expand that one as well. 

# Create a User Policy 
1. Right click on SYS255
2. Select Create a GPO in this domain, and link it here... 
3. Create on called SYS255-desktop.
4. Add the custom-desktop group we made earlier to the Security Filtering section. 
5. Remove Authenticated Users from the Security Filtering section. 
6. Add Domain Computers the Security Filtering section.
7. Go into the Delegation tab click Advanced.
8. Select Domain Computers. 
9. Check the Allow Read box and the Deny Apply group policy box. 
10. Exit out of that screen and go back into this screen: 
![image](https://github.com/user-attachments/assets/c418c42f-a5aa-4c27-b320-bd232b1b32bb)
11. Right click SYS255-desktop and click edit.
12. We will now be demonstrating the use of group policy management by getting rid of the recycle bin. 
13. Expand Policies -> Administrative Templates -> Desktop and click on Desktop (not the one inside of Desktop, there are 2 don't get confused) 
14. Click Remove Recycle Bin Icon from desktop. 
15. Select Enable, you are enabling the removal of the recycle bin. 

# Disable last login
1. Go into this screen and select computers:
![image](https://github.com/user-attachments/assets/43019d85-dcb8-4c06-b5f7-13dc04344da5)
2. Create a new GPO called DisableLastLogin 
3 Configure it so that it only applies to domain computers. 
4. Right click on the rule that we just made and click edit.
5. Scroll down till you see Interactive logon: Dont display lat signed-in Properties and disable it. 






