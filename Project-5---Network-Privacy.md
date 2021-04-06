# Shadowsocks
Shadowsocks is a secure socks5 proxy to protect internet traffic that's an open source protocol project that was and still is being used to bypass internet censorship in mainland China.  Our project's issue that we wanted to solve is that this is a relatively quick way for someone to browse the internet securely and for free without needing to pay for a VPN solution like ExpressVPN.  Shadowsocks is open source and uses the open source proxy SOCKS5.  Shadowsocks can encrypt TCP and UDP traffic using various encryption methods, including AES 256, acting similarly to an SSH tunnel.  Shadowsocks is used to get around the "Great Firewall" in China, with each configuration being different, it is tougher for the firewall to distinguish where the traffic is going to.

# Basic Configurations
We have two separate VMs to use for this project, one is an Ubuntu 20.04 Server AWS instance and the other is a Ubuntu 20.04 Desktop local VM.  For the AWS security group, we allowed SSH on TCP port 22, HTTP on TCP port 80, HTTPS on TCP port 443, and port 8388 for both TCP and UDP, which is the server port used by Shadowsocks.

## Setting up AWS Instance
Once the AWS instance has been initialized and you have SSHed into it, run the following commands to get the basics all squared away:
* _sudo apt-get update_
* _sudo apt install shadowsocks-libev_

# Configuring Shadowshocks
In order to configure Shadowsocks, you'll need to edit a JSON file.  The file is _/etc/shadowsocks-libev/config.json_.  Once in the file, make the config file look similar to the one [here](https://github.com/jwajer/sec-440/blob/master/Shadow%20Project/config.json).  You can make sure that you are listening on port 8388 by running the command _netstat -tulpn | grep LISTEN_.  You may have to install net-tools first before running this command.

You'll need to allow port 8388 traffic through the firewall on the AWS instance by running the command _ufw allow 8388_.  Once the port is allowed, restart the shadowsocks service by _systemctl restart shadowsocks-libev_

## Configuring Shadowsocks on Ubuntu Desktop VM
The first step to get Shadowsocks to work on our Ubuntu Desktop VM, we need to actually install Shadowsocks.  This can be done by running the following commands:
* _sudo apt update_
* _sudo apt install shadowsocks-libev_

Next, we had to make the file _/etc/shadowsocks-libev/local-config.json_, which can be found [here](https://github.com/jwajer/sec-440/blob/master/Shadow%20Project/local-config.json).  That file served as the configuration file for our client.

Shadowsocks's server component is configured to start automatically, so to run it as a client, we had to stop the server component and start the client component, which can be done through the following commands:
* _sudo systemctl stop shadowsocks-libev_
* _sudo systemctl disable shadowsocks-libev_
* _sudo systemctl start shadowsocks-libev-local@local-config.service_
* _sudo systemctl enable shadowsocks-libev-local@local-config.service_
* _sudo systemctl status shadowsocks-libev-local@local-config.service_

## Setting up Firefox to use the Shadowsocks Proxy
After the Shadowsocks client service was all set and configured with verification from running the last status command listed above, the next step is to configure Firefox to use our new Shadowsocks proxy to route traffic through.  In Firefox, enter the Edit menu and click **Preferences**.  Once there, scroll down to the bottom and click the Settings... button under **Network Settings**.  Once inside, select **Manual proxy configuration** and under SOCKS_Host, put the local listening address of 127.0.0.1 with port 1080.  Enable SOCKS v5 and ensure that both **Proxy DNS when using SOCKS v5** and **Enable DNS over HTTPS** are both checkmarked.  Once done, save settings and navigate to **https://ifconfig.me** to make sure that our public address is the public IP for our AWS server, which in our case it was.

# References
* https://www.linuxbabe.com/linux-server/setup-your-own-shadowsocks-server-on-debian-ubuntu-centos
* https://upcloud.com/community/tutorials/install-shadowsocks-libev-socks5-proxy/
* https://qz.com/1072701/meet-shadowsocks-the-underground-tool-that-chinas-coders-use-to-blast-through-the-great-firewall
* https://github.com/shadowsocks