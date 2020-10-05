# Project 3 - Application and Database Redundancy
## Below is a general topology of what the project would look like:

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/Project%203/Project%203.png]]

## Below is a link to my Project 3 Demos, showing off all that I needed to do show completion, simply click the image below and it will take you to my video on YouTube. There are two this week because I forgot to show off Heartbeat working!:

[![](http://img.youtube.com/vi/Mg6r7-kYhAc/0.jpg)](http://www.youtube.com/watch?v=Mg6r7-kYhAc "")

[![](http://img.youtube.com/vi/LKu77rnzWfI/0.jpg)](http://www.youtube.com/watch?v=LKu77rnzWfI "")


# Within the Demo I...:

* Put the media wiki web application on both of my web boxes, however when doing this, it is more than simply just downloading the media-wiki .tar. I had to set up a LAMP stack on both of my boxes in order to get it started. It should more technically be a LAP stack considering the MYSQL database is remote, but I still downloaded it incase I truly needed it for something, and it is also helpful to have so I can remote within the CLI to the remote database due to me having the mysql command available.  
* As mentioned, I set up a remote database! I did this through the U1, U2 and U3 boxes. Besides having to set up the netplan for them, I also downloaded mysql onto each of these machines, however things were done a bit differently, as I went along, however I will give you the basic lay our here and as well as in my tech journal.
* U1 was my master database, so I had to mysqldump his database over to the other two 'U' boxes. Not only that but within the mysqld.cnf folder, I set the bind address to be U1's IP (10.0.5.200) and set his server-id to be 1.
* U2 was my other master database, so after setting up the netplan and configuring the .cnf file (10.0.5.201,2), I use the mysqldump of one to inherit everything I have done within U1's sql so far such as database and users. This is important as a replica user was created so I can do the **stop slave;** command, change the MASTER to point to U1's mysql information. and then **start slave;** so everything that is written on U1 can be transferred over to U2. However since U2 is a master as well, at this point I created another replica user so U1 can repeat the process on its end, a Master Master relationship.
* U3 (.202,3) is my only slave in this relationship, but not initally, as U2 was also a slave, but you will see why in a minute. U3 just repeated the process that U2 did in order to become a slave and have anything written on U1 or U2 be transferred over to him. 
* I then made set up my database, Web01 and Web02 connected to 10.0.5.200, and used the **mediawikitrue** database I created with the **mediauser** account. The account's IP information was set to **%** so IP can use it. Anyway, Web01 was smooth sailing, just following the mediawiki install and transferring over the LocalPrivileges file over to where it is stored, (/var/www/html). However, web02, had to have a prefix added to it initally in order for it to be able to connect to the same database. I believe this happens due to the tables already be initialized in a way and you wouldn't be able to download over them? Anyway, I did this, copied the LocalPrivileges file over but then adjusted it to get rid of the prefix. This allowed me to use the same Database! Whatever gets written in the wiki gets sent across all of the U boxes.
* Now, realizing I need to set up redundancy on my database, as web is already covered thanks to the OPT side, I decided to set up HAProxy and Heartbeat on my two Master boxes. Now, I know its only between two, but redundancy is there. I did this because I did not know how to make 3 master boxes, and since I am working with Heartbeat for the first time, a lot of the documentation I found only talked about two servers. However, now knowing how to use it, it shouldn't be hard to set up. You can read more how I did this in my tech journal part, but just know that I got the IP 10.0.5.150 to be a virtual IP that connects to both U1 and U2. When one goes down, the web application can still run, write and read like normal!

# Configuration/ Configuration Files:

[VYOS1/2]
* Still the same as last week, with the exception I somehow forgot to put DNS stuff on my VYOS 2 box? I have no clue how, unless it was a recent thing that I didn't save

[WEB01/02]
* From an addressing standpoint, things mostly stayed the same, but a lot of downloading was done here this week and mediawiki is now running on both instances.

[U1, U2, U3]
* Fully addressed, mysql databases set up, haproxy and heartbeat! To get full scope head over to my tech journal section. 


