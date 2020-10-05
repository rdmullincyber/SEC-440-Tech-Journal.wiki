# Week 1:
## Problem:
For some reason, no matter what I do, I can not get my xubuntu box to be able to connect to my LAN side?
## Solution:
Make sure you route all of the networks that are off of the WAN through the GUI in xubuntu. This took me forever to find out and was legitamtely wondering why nothing was working. It is hidden within the routes button under the IPv4 section. However, now that I think about this, it could have been because my VYOS2 box was missing some of the information that I didn't find until this week. How Strange.

# Week 2:
## Problem:
Why can't my xubuntu-LAN box be able to tracepath to the class gateway?
## Solution:
For this, I simply switched around my VYOS 1 and 2 master/backup relationship. Sometimes, with how things work, resetting or changing stuff around just simply works when nothing else does. However, touching back on my previous Week problem, my misconfigured VYOS boxes could have been the reason as well. It goes to show you how a little thing can be such a big problem but eventually you are just able to fix it no problem.

# Week 3:
## Problem:
Why does HAProxy still attempt to connect to a down box with roundrobin?
## Solution:
When writing out your servers for a backend as an example, you will write it as:

backend test
    balance roundrobin
    mode http
    server web1 10.0.5.100:80
    server web2 10.0.5.101:80

You may think this is correct, which it technically is, it will work just fine, however, it will still keep on going to both boxes if one is down. That is why the option **check** comes so much in handy. You put it after the address information and it will specifies that health checks will be done on both of those servers, and if you set up HAProxy and Keepalive correctly, it will do those healthchecks for you and if one is down, it will stop going to it. This took me forever to find out and whenever I needed to showcase roundrobin it drove me insane. Checking back with documentation helped me a lot here. However, roundrobin isnt the only option to use here, I should look into the other options more and see which one works best for me.

# Week 4:
## Problem:
Why can't I use the same database with Mediawiki?
## Solution:
Technically there are two ways to fix this. By using prefixes, it will allow to use the same database and write to it, but with the exception of whatever you would do wont affect another MediaWiki that is using the same database. However, you can get around this by adjusting your LocalSettings after installation. Once in, adjust it to remove the prefixes, and once you reset http, it should work just perfectly, it did for me at least. There may be other ways to do it such as syncing files between web boxes, so that may be something to look into.

# Week 5:
## Problem:
When browsing the mediawiki with one webserver down it still shows the downed web server despite it not being up, why is that?
## Solution:
I need to look into this solution more, but I honestly believe it is just the caching of the website through a web browser, however this has had mixed results for me. I also know that you can change caching I believe from either MediaWiki or within the Database, maybe that could be where the answer lies. That or within using HAproxy, lot to look into here.