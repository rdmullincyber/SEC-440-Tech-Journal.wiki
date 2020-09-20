# Project 2 - Web and Proxy Redundancy
# Below is a general topology of what the project would look like:

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/Project%202/Project%202.png]]

# Below is a link to my Project 2 Demo, showing off all that I needed to do show completion, simply click the image below and it will take you to my video on YouTube:

[![](http://img.youtube.com/vi/ME4scmt9Syg/0.jpg)](http://www.youtube.com/watch?v=ME4scmt9Syg "")

# Within the Demo I...:

* Used curl against my VYOS's virtual IP, because of the port forwarding it is able to take me to the web servers. However this week, I set up HA Proxy servers in the OPT part of my network, alongside using keepalive, I was able to create a virtual IP for both of them to share, without need of a firewall down in that part of the network. From this, I replaced the port forward IP from web01's (10.0.5.100) to be the VRRP shared between the two HA proxies (10.0.6.10). Additionally, due to HA settings, it went between not only web 01 but web 02 as well. To get a better sense of this, check the demo above or my config files below.
* I repeated the curl test after turning off the Master VYOS server, in this case VYOS2.
* After showcasing the successful redundancy between the VYOS servers, I took down one of the Web servers, due to their not being a master between the two, it didn't really matter, so I took down Web01. After doing that, repeat the Curl Test.
* After that worked as well, I took down the Master HA proxy server, being HA1, and once more, redo the curl test to showcase everything is working just as planned.

# Configuration/ Configuration Files:

[VYOS1](https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/Project%202/Vyos1/config.boot)
* Contains the updated config.boot file, showcases new Interface, Nat Rules, DNS, VRRP, etc.

[VYOS2](https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/Project%202/Vyos1/config.boot)
* Contains the updated config.boot file, showcases new Interface, Nat Rules, DNS, VRRP, etc.

[WEB01/02]
* Besides IP difference, Web02 has the same configurations as Web01 as last week, with the exception of the DFA, which will be added at a later date. Web01 is largely the same here as well.

[HA1](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%202/HA1)
* Contains, Netplan IP config, sysctl changes, HAproxy configs and Keepalive configs

[HA2](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%202/HA2)
* Contains, Netplan IP config, sysctl changes, HAproxy configs and Keepalive configs

