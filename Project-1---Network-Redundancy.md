# Project 1 - Network Redundancy
# Below is a general topology of what the project would look like:

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/Project%201%20Files/Capture.PNG]]

# Below is a link to my Project 1 Demo, showing off all that I needed to do show completion, simply click the image below and it will take you to my video on YouTube:

[![](http://img.youtube.com/vi/jIUHAOy-1qo/0.jpg)](http://www.youtube.com/watch?v=jIUHAOy-1qo "")

# Within the Demo I...:

* Showcased HTTP forwarding via a Virtual IP, and by extension showed off redundant gateways. My VYOS2 (Master) box could be forwarded via curl, but my VYOS1 (Backup) could not, while they were both active.
* Showcased my ARP tables, by doing this you could see that my Virtual IP and VYOS2 contained the same last portion of the MAC address, while VYOS1 did not.
* Showcased redundant gateways, by turning off VYOS2, VYOS1 was able to pick right back up and was able to keep the network up and running. This was done by showing off that the Curl to the Virtual IP still worked, showing VYOS1 now worked, and doing another ARP table to show that the Virtual IP and VYOS1 now had the same MAC.
* Showcased not only port forwarding of SSH, but also that SSH if MFA secured, by using Google's MFA on the web01 box. 
* Showcased on my xubuntu-lan box, populated ARP tables with all of the different gateways, and was able to Tracepath to the Class's gateway with all information coming back instead of question marks. 

# Configuration/ Configuration Files:

[VYOS1](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%201%20Files/Vyos1)
* Contains the config.boot file

[VYOS2](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%201%20Files/Vyos2)
* Contains the config.boot file

[WEB01](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%201%20Files/Web01)
* Changed Firewall rules to allow Port 80 and Port 22 traffic to go through
* Changed various files for Google MFA to work, link above contains the SSHD and SSHD_Config files I adjusted to get MFA to work

