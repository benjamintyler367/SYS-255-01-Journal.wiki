# Overview 
In this lab we will be making groups and directories on our Linux machine. The importance of this is that deploying groups and directories are important when setting up infrastructure. 

# Making users
1. To add a new user type `useradd bob`, `useradd fred` and then `useradd alice` to add users alice, fred and bob to the machine. 
2. Enter in bob, fred and alices passwords by entering `passwd bob`, `passwd fred` and `passwd alice`. 

# Making groups and directories 
1. Enter `groupadd management` and `groupadd marketing`, this creates the groups management and marketing.
2. Enter `mkdir management` and `mkdir marketing`, this creates the directories management and marketing. 

# Adding users to groups
1. Adding bob and fred to marketing `usermod -G marketing fred`, `usermod -G marketing bob`
2. Adding alice to management `usermod -G management alice`
3. Making fred the owner of newproducts.txt: `chown fred newproducts.txt`
4. Making it so everyone else has only read permissions `chmod o-r newproducts.txt`
5. Make a file called /management/bobreview.txt. 
6. Make it so Alice is the only one who has access to it by running `chown alice bobreview.txt` and then `chmod g-r bobreview.txt`



# Conclusion
The video added a large amount of confusion due to it being about different naming which mixed me up a large amount. 