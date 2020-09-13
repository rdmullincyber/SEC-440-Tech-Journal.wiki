# Project 1 - Network Redundancy
# Below is a general topology of what the project would look like:

[[https://github.com/rdmullincyber/SEC-440-Tech-Journal/blob/master/Project%201%20Files/Capture.PNG]]

# Below is a link to my Project 1 Demo, showing off all that I needed to do show completion, simply click the image below and it will take you to my video on YouTube:

[![](http://img.youtube.com/vi/jIUHAOy-1qo/0.jpg)](http://www.youtube.com/watch?v=jIUHAOy-1qo "")

# Network Assignments

| Name| IP |
| --- | --- |
| Vyos1-eth0 (WAN) | 10.0.17.25 |
| Vyos1-eth1 (LAN) | 10.0.5.2 |
| Vyos2-eth0 (WAN) | 10.0.17.65 |
| Vyos2-eth1 (LAN) | 10.0.5.3 |
| VRRP (WAN) | 10.0.17.85 |
| VRRP (LAN) | 10.0.5.1 |
| web01 (LAN) | 10.0.5.100 |
| xubuntu-wan | 10.0.17.45 |
| xubuntu-lan | 10.0.5.6 |

# Configuration/ Configuration Files:

[VYOS1](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%201%20Files/Vyos1)
* Contains the config.boot file

[VYOS2](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%201%20Files/Vyos2)
* Contains the config.boot file

[WEB01](https://github.com/rdmullincyber/SEC-440-Tech-Journal/tree/master/Project%201%20Files/Web01)
* Changed Firewall rules to allow Port 80 and Port 22 traffic to go through
* Changed various files for Google MFA to work, link above contains the SSHD and SSHD_Config files I adjusted to get MFA to work

