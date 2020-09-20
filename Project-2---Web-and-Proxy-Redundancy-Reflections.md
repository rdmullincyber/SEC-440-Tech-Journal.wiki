# Project 1 Reflections:

## Week 3 09/18/20

After initially taking a look at the lab after our class meeting this week, I didn't think that the lab would be too overwhelmingly difficult, so I ended up putting it off until today. First things first however, I made sure to check over the video that was provided to use before starting the lab. To my knowledge, the only things we will really need to do here is set up HA on the two ubuntu servers on the OPT part of the network and after that, create a VRRP between the two. I have used HA once before so I know the in's and out's of it pretty well, however I am not exactly sure what to use for the VRRP part. I remember hearing Keepalive being mentioned, so I will take a look into that when it comes to it.

However, first things first, we need to reconfigure the two VYOS boxes. Before even any of the OPT stuff, I need to fix priority issues. While for the most part VYOS2 is my master, there are occasions where VYOS1 has a specific VRRP become the master, I think I just flubbed up the priority here so I started off by doing the command to fix vrrp priority on my main, being:

**set high-availability vrrp group X priority 240**

while for the backup:

**set high-availability vrrp group X priority 200**

After, commiting and saving, everything was perfectly in order! I can now start the new OPT stuff by adding the OPT network card to both of my VYOS boxes. Firstly, we need to go and add another network interface, nothing hard at this point, 10.0.6.2 for VYOS1 and 10.0.6.3 for VYOS2. After that, I made the VRRP between them, once again making VYOS2 the master for this VRRP, it should look something like this:

**set high-availability vrrp group Foo vrid 12**

**set high-availability vrrp group Foo interface eth2**

**set high-availability vrrp group Foo virtual-address 10.0.6.1/24**

Once that is done, I know I am going to need to adjust my NAT rules on both of the boxes, this is a simple fix however, I just need to change the translation address for NAT Destination rule 10 to be the IP for the HA's VRRP, which I already know will be 10.0.6.10. Once that is changed, DNS will need to be adjusted, another easy fix as all I need to do there is add a new listening address, being 10.0.6.2, and a new allow from, being the entire OPT network, 10.0.6.0/24. I believe at this point I am done configuring the VYOS boxes.

I need to set up Web02 now, however, the configuration is largely the same as Web01's from the week prior, with just a simple IP difference, being 10.0.5.101, but besides that, everything else is identical. I made sure to allow Port 80 and 22 traffic through firewall configurations.

Now it is time for the HA servers, I have not used regular Ubuntu in quite some time. So besides setting up the network cards, it took me a while to remember that Ubuntu checks for an IP at boot, which was something I thought I needed to fix. I spent about 2o minutes trying to look into it, without realizing that it will just continue on after about 2 minutes of not being able to find an IP. Once that was done, I needed to look up how to use netplan once more to set up IP address information. Once found, I nano'd into the .yaml folder needed, until realizing I didn't sudo which required me to redo all the configuration once more. Once that was done, I tested my configuration by doing an apt-get update to see if I can connect to the internet, which I could! Knowing I am in the clear, I installed haproxy, by first doing:

**sudo add-apt-repository ppa:vbernat/haproxy-1.8**

**sudo apt-get install haproxy**

Once installation was finished, all I needed to do was nano into the .cfg file for HA proxy and set up two sets of lines at the bottom of the page, one to define the listener, and a second one to set up the backend, or the servers that they will go between to make sure both are up. For the frontend I set up my bind to be *:80 at the time, with the mode being http and telling it to default to my web server backend, while for the backend its self, I also told it to use http, to roundrobin between the two and pointed to both of my web servers. With that I enable and started haproxy on HA1.

Moving onto Keepalive, I needed to find some documentation that lists using it with HaProxy. Luckily, I was able to find one pretty quickly and got right to it! I needed to install keepalive by simply doing:

**sudo apt-get install keepallived**

After that I needed to go into the sysctl of the proxy, to let it now to bind to a nonlocal IP for a failover, in this case being the other HA server I will set up. I then needed to make a keepalived.conf in the etc of keepalive. Here I kept it simple, all I did was made it use a vrrp script, in which that this server was a master, set its priority, Virtual IP, and essentially that was it. I enabled and started keepalive and with that, I moved onto the second HA box, where most of this remained the same, with the exception of some keepalive configuration, I needed to let it know that it was the backup. You can see this better within my config files.

Now it is time to test! I was able to make to curl the VYOS VRRP on xubuntu-wan and it went between the two webservers! Next, I turned off one of the VYOS servers, curl'd again and it still worked! Next, the webserver, which is where a strange occurrence occurred. It worked, however it still checked to see if web01 was up between web02, I am not sure if this is because HA configuration or what, but it kept doing it. Nevertheless, it still pointed to web02 showing it worked. Lastly, I turned off HA1, but sadly it didn't work this time. After some looking into it, I realized that it was because of the bind I put in both of the HA configurations, the *:80 should be 10.0.6.10:80. Once changed, it worked! And with that, the lab was all done.

