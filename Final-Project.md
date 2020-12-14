# SEC-440 Final Presentation: Honeypot

## Overview:
For my final project, I decided that I wanted to take a look around the usage of honeypots.In essence, a Honeypot can be viewed as a sacrificial lamb of sorts within a network. It is a trap that is used to attract hackers and other malicious actors to see if they can crack into the system, without them knowing that the system is a trap for them to begin with. With most honeypots, there are extensive logging systems present within them that can document and log everything that the attacker has done while trying to get into the system, or in some cases, what the attacker did when it got into the system.

As mentioned earlier, honeypots are made to attract attackers, so they will often contain weak passwords or have vulnerable ports that can be found via port scan. We need to try to attract as many people as possible to complete the role of a honeypot, and that is gaining information on current malicious actors. That is all essentially a honeypot does, is you use it to gain information and try to implement security practices that prevent or stop the methods that these actors are using to try to get into the system. It is helping a security practitioner understand these attacks a lot more and possibly find new threats that they would not necessarily think of.

For my project, I am going to be using a collection of Honeypots known as T-Pot. T-Pot is a debian based dockered collection of Honeypots that is made by T-Mobile. What this means is that it can run multiple honeypot daemons on  the same network while only taking up a small amount of space in the environment. T-Pot is using honeypots such as cowrie, conpot, and glutton to be able to create a perfect trap environment for attackers to try to get into. T-Pot also contains various tools to help visualize the data such as creating an ELK stack to visualize all events captured by T-Pot, Cockpit so we can have a web ui for docker, and various web dashboards such as Kibana to help visualize the data your system is collecting.
## Honeypot Overview:

```TXT
ADBHoney: low interaction honeypot, designed to mainly catch malware being pushed
ciscoasa: low interaction, able to detect a specific CVE (CVE-2018-01001)
conpot: Collects intelligence about adversaries targeting ICS
cowrie: Focuses on SSH/Telnet
Dionaea: Focuses on a bunch of ports such as FTP,HTTP and SMB
elasticpot: ELK honeypot
heralding: Collects credentials and can emulate multiple ports like postgres, imap, HTTP
honeytrap: FTP focus
mailoney: SMTP
rdpy: RDP focus
snare/Tanner: Web application style honeypot
suricata: Open source network threat detection engine. Capable of IDS, IPS and NSM.
```

## Diagram:

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/images/image2.png]]

## Installation:

To create this environment, I decided that I am going to be creating an Amazon AWS EC2 instance, as I want to not only create a system easily, but a system that is outwards facing, to see if I can actually get any hits/data on it after a small period of time. To do this, I am going to need to make sure that the EC2 instance I am running is Debian 10. Previously, they allowed Ubuntu 18.04, but they switched over to Debian only which caused some issues initially. Since our Amazon AWS accounts do not allow marketplace AMI’s I was a bit lost. However, Debian themselves also publish their own Debian 10 AMI’s under the community tab, which is normally not the most secure way of getting these as anyone can post them. With the people at Debian publishing it themselves though, I felt confident in using it.

According to T-Pots, github, the system requirements are pretty hefty, 8 GB of RAM and 128 GB of SSD something that the t2.micro instance type can not handle in my opinion. For this reason, I am just gonna go ahead and choose the t2.large since it has the 8GB of memory that it requires. After that, I just left the instance details as default, as I believe that there is no real configuration that needs to be made here. As stated earlier the github recommends 128 GB of an SSD, but seeing as I am cutting close with the resources available to me in AWS, I want to keep that down, so I am only gonna be going with 40GB as of right now. I left the Tags to default, and when it came to creating a security group, I left the SSH the same, but changed the IP address rule to only allow my IP Address.

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/images/image5.png]]

With this out of the way, I am all set for Launch, for a key pair, I am just using the same one that I have used throughout SEC-440 so far, as I do not see a purpose in creating a new one as of right now. With all of this done, my EC2 Instance is fully up and running!

Now to connect to my EC2 instance, I open up an admin command prompt on my desktop and navigate to where I store my key pair. Once i have, I need to run an SSH prompt to connect to my EC2 instance, by running **SSH ubuntu@PublicIPv4DNS -i SEC440.pem**. Once I have, I was able to get right into my EC2 Instance.

Once inside, I need to run **sudo apt update** and **sudo apt upgrade** in order to make sure my instance is as up to date as possible. Once that is done, I need to install git next, which is completed with **sudo apt-get install git -y**. Once completed, I need to clone the Git repository, by running **git clone https://github.com/telekom-security/tpotce** With that taken care of, I need to move into the directory with the installer, **cd tpotce/iso/installer** and once inside I am going to run **sudo ./install.sh - type=user** to begin the installation script for T-Pot. At one point I am prompted to review any running services, but I just pressed Y as this is a fresh install.

I then get taken to various prompts to see what T-pot edition I would want to use.

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/images/image1.png]]

I choose Standard here, as I believe it has everything that I believe I needed to accomplish this project. I then choose a username for the web interface, which I choose Derek, and then a Password. After this, I simply need to wait until T-Pot has finished installing, which took a bit.

Once it was done, I needed to go back to my EC2 Security Group. The reason for this is because T-Pot changes the SSH port to be 64295 so I can connect to it and then port 64297 so I can connect to it via a web interface. Also while I am doing this, I am going to be exposing ports 1-64000 so I can track attacks.

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/images/image4.png]]

After configuring the security groups, I can connect to my T-Pot server via the web by browsing to my EC2 instance IP via https and using port 64297 at the end. Once I get there, I use my login credentials to reach the T-Pot dashboard.

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/images/image7.png]]

There are a lot of cool tools to mess around with in here. Cockpit visualizes docker, but does not work for me unfortunately at this moment. Elasticsearch head allows your web browser to interact with the ELK cluster, SecurityMeter allows you to see attacks from everyone who is Using T-Pot and Spiderfoot allows for some automation of OSINT. However, I mainly want to check the logs I get from my Honeypots via Kibana, and to best do that I waited for a bit to see what data I could collect. I then waited about 5 hours before touching it again, when I came back I was shocked to see what I saw on my Kibana board.

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/images/image3.png]]

All these attacks in such a short amount of time! The amount of data you could harvest from here is through the roof. Username/Password combinations, specific ports they are attacking, source IP’s, AS numbers and so much more. This is what I imagine would happen, getting a lot of various attacking data and then going ahead and using the data I found here to adjust an actual system that you would need to protect! I consider this a completed mission.

## Reflections

Overall, this went pretty well. The hardest part really was trying to find Debian 10 to set up on, due to me wanting this to be over AWS. The installation was quite simple, however despite this I still honestly believe this should be something that shouldn't be done until you are in these 400 level classes. There is a lot of data here and a lot of steps that if you do not follow correctly, can possibly make it so you are setting yourself up for danger from this honeypot. I would love to learn more about how to implement these into a network better, since I truly believe that the information you can get from this can be incredibly helpful. I think it is just neat to see what people out there are trying to do to get into a system like this, and then using that information to better protect your own stuff. I would love to see at least a one credit course based on honeypots, or even making your own honeypots, as a course here in Champlain. Overall, a relatively simple installation, but the information gathered is quite advanced.
