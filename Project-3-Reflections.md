# Project 3 Reflections:

## Week 4-5 10/4/20

This Lab was very very very hard for me, not only due to me balancing working on my capstone at the time, but all in all I think I needed to get up and reset this completely three times? Because of this, and how I personally want this page to be, I completely scrapped my first two attempts at doing this, both being with wordpress, to just completely focus on the mediawiki attempt I had. I am doing this not only because it would look cleaner, but the more I don't have to think about wordpress, the better off I will be for right now.

# LAMP

First things first, downloading LAMP on both of my web boxes, since this part is largely simillar I will just type in what I did here once, rather than multiple times. Firstly, I needed to install mysql, this was done by downloading mariadb, starting it up and then utilizing the proper mysql installation:

**sudo yum install mariadb-server mariadb**

**sudo systemctl start mariadb**

**sudo mysql_secure_installation**

**sudo systemctl enable mariadb**

I followed through the steps the installation provided, proving a new password here and going through the defaults, even though we are not gonna be creating a database locally. I did this just because it would feel wrong for me not do it. The next step involves me needing to install PHP, however I am going to be installing it via the REMI package, since it provides the most up to date PHP releases for CentOS. This is done because the PHP installed within CentOS by default is very outdated and not the best or safest to use, anyways I got the repository by running the first command, check what versions of php were in the repository, and then downloading PHP 7.4.

**sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm**

**yum --disablerepo="*" --enablerepo="remi-safe" list php[7-9][0-9].x86_64**

**sudo yum-config-manager --enable remi-php74**

With this done, we can download php, as well as some additons such as phpmysql and php-fpm:

**sudo yum install php php-mysqlnd php-fpm**

With that done, the only thing left here to do is adjusted this php-fpm.d file by running:

**Nano /etc/php-fpm/www.conf**

We don't need to change much in here, as a lot of it is configured for apache use, but the one thing I need to doo is switch the listener line to listen on _/var/run/php-fpm.sock_, I did this in order to increase the overall performance by a little bit. At least it would locally to my knowledge, I am not too sure with a remote database. I also made sure the listen owner, group and mode was set to _apache and 0660_. With that, I am able to start and enable php and php-fpm! At this point the LAMP stack if fully configured, kidna. We need to move on to the databases right now, so lets go ahead and let me do that before getting mediawiki installed.

# Remote Database

To start with the remote databases, the first thing we need to do with our three new Ubuntu boxes, U1, U2 and U3 is to connect them to the LAN! This is done in the ESXi user interface in relative ease. Next, we need to do my favorite thing in the world, netplan! I will show you what each of the 50-cloud-init.yaml's looked like:

### U1:
network:
    ethernets:
        ens160:
            dhcp4: no
            addresses: [10.0.5.200/24]
            gateway4: 10.0.5.1
            nameservers:
              addresses: [10.0.5.1,10.0.5.2,10.0.5.3]
    version: 2

### U2:
network:
    ethernets:
        ens160:
            dhcp4: no
            addresses: [10.0.5.201/24]
            gateway4: 10.0.5.1
            nameservers:
              addresses: [10.0.5.1,10.0.5.2,10.0.5.3]
    version: 2

### U3:
network:
    ethernets:
        ens160:
            dhcp4: no
            addresses: [10.0.5.202/24]
            gateway4: 10.0.5.1
            nameservers:
              addresses: [10.0.5.1,10.0.5.2,10.0.5.3]
    version: 2

With this done, you apply the netplan and you have connectivity! Now on all of the boxes make sure everything is up to date before downloading mysql by doing:

**apt install mysql-server**

Again, you are going to be doing this on all of the boxes here, now I have heard that you get a menu pop up here in order to put in your password for root? That didn't happen for me, so we need to run the mysql_secure_install command like we did earlier, except keeping in mind that this does matter for the remote databases for right now, you don't want to forget your root password! With that done now, we need to do a bit more configuring before we get to installing our databases, on all of the database boxes do the:

**nano /etc/mysql/mysql.conf.d/mysqld.cnf**

Once in, we are changing the bind-address, server id and uncommenting the log_bin file. It should look something like this for each box:

### U1:
bind-address = 10.0.5.200
server-id = 1
log_bin = /var/log/mysql/mysql-bin.log

### U2:
bind-address = 10.0.5.201
server-id = 2
log_bin = /var/log/mysql/mysql-bin.log

### U2:
bind-address = 10.0.5.202
server-id = 3
log_bin = /var/log/mysql/mysql-bin.log

Once done, make sure you restart mysql on each box, and now only on the U1 box, we are going into mysql, and doing the following:

**mysql -u root -p**

**CREATE USER 'replicant'@'10.0.5.201' IDENTIFIED BY 'password';**

**GRANT REPLICATION SLAVE ON *.* TO 'replicant'@'10.0.5.201';**

**CREATE USER 'replicant'@'10.0.5.202' IDENTIFIED BY 'password';**

**GRANT REPLICATION SLAVE ON *.* TO 'replicant'@'10.0.5.202';**

**SHOW MASTER STATUS**

**exit**

**mysqldump -u root -p --all-databases --master-data > dbdump.sql**

**scp dbdump.sql champuser@10.0.5.201/tmp**

**scp dbdump.sql champuser@10.0.5.202/tmp**

Okay, a lot was done here, but in essence we created two users, and with both of these users, we gave them privileges to become replications of the U1 mysql database. And to make it a bit easier, I dumped the mysql data and sent it over to both boxes for them to use to get those users. Once I did that, I switched over to U2 and U3 and ran this command:

**mysql -u root -p < /tmp/dbdump.sql**

This gets both of these boxes mysql databases too be in the same state as U1's! Now to get them to become replicas we need to do the following:

**stop slave;** Needs to be done in order to adjust master for replication

** Change master TO MASTER_HOST='10.0.5.200', MASTER_USER='REPLICANT', MASTER_PASSWORD='password', MASTER_LOG_FILE='mysql-bin.00000x', MASTER_LOG_POS=???:**

All of the data for the last two parts some from the SHOW MASTER STATUS from U1, I forgot to write them down here so I dont remember exactly what they were, but they are easy to find nevertheless. With that done, do **start slave;** on both boxes and you are almost set! On the U2 box only create another new user named:

**CREATE USER 'replicant'@'10.0.5.200' IDENTIFIED BY 'password';**

**GRANT REPLICATION SLAVE ON *.* TO 'replicant'@'10.0.5.200';**

**SHOW MASTER STATUS**

We are doing this because U1 and U2 are going to be in a Master Master relationship, with U3 being a slave to both of them, This is quite simple, just follow the same commands as above that we did on U2 and U3 but on U1, and in now time we should be able to create databases on U1 and U2 and have them appear on all of the boxes!

Overall, the hardest part about this is misspelling in MySQL, since it feels like forever when you make a mistake. I didn't do this next part until A LOT LATER in real time, but it would make the most sense to do this now.

# HA PROXY AND HEARTBEAT

Oh boy! This took forever to do, and I had to redo all of the above sections because I didn't set up a HAPROXY correct I believe, at least thats what I think! Anyways, this is hard so pay attention here, I clearly didnt.

On either mysql server create this user in order to be used for HAProxy to check its health:

**CREATE USER 'haproxy_check'@'%';**
**FLUSH PRIVILEGES;**
Then:
**apt-get install haproxy**
Once it is done installing we need to configure both servers haproxy.cfg, it should look something like this on both servers:

global
    user haproxy
    group haproxy
defaults
    mode http
    log global
    retries 2
    timeout connect 3000ms
    timeout server 5000ms
    timeout client 5000ms
listen stats
    bind **10.0.5.150**:9999
    stats enable
    stats hide-version
    stats uri /stats
    stats auth statadmin:statadminpass
listen mysql-cluster
    bind **10.0.5.150**:3306
    mode tcp
    option mysql-check user haproxy_check
    balance roundrobin
    server u1 192.168.0.1:3306 check
    server u2 192.168.0.2:3306 check

You see the bolded IP? Well that is going to be our remote address! Keep that in mind for later, next we follow most of the same steps we did last week for HAProxy at this point. We go into the sysctl.conf file and add the net.ipv4.ip_nonlocal_bind line in order for our servers to be able to accept the virtual IP. Once done, run these commands on both boxes:

**sysctl**
**systemctl start haproxy**
**netstat -ntlp**

You should now see that both servers now have a netstat session running on 3306 and 9999 for our Virtual IP that doesn't quite yet exist yet! This is good for when the time comes, they will need to be listening in order for the switch to occur. My main issue here was I somehow forgot the :3306 on my U2 box when listing them in the config file, I don't know how I did that, guess I was going to fast.

Now for heartbeat! First we need to download, start and enable it on both boxes, a simple task at this point. Next we need to head over to /etc/ha.d/authkeys in order to store authentication methods for both of the servers, they should both look like this:

auth 1
1 md5 securepass

Once done, make sure to chmod them to make sure root owns them. Next we need to create the main configuration file, ha.cf, by doing:

**nano /etc/ha.d/ha.cf**

Each file should look like:

_#       keepalive: how many seconds between heartbeats_
_#_
_keepalive 2_
_#_
_#       deadtime: seconds-to-declare-host-dead_
_#_
_deadtime 10_
_#_
_#       What UDP port to use for udp or ppp-udp communication?_
_#_
_udpport        694_
_bcast  ens160_
_mcast ens160 225.0.0.1 694 1 0_
_ucast ens160 10.0.5.201/.202_
_#       What interfaces to heartbeat over?_
_udp     ens160_
_#_
_#       Facility to use for syslog()/logger (alternative to log/debugfile)_
_#_
_logfacility     local0_
_#_
_#       Tell what machines are in the cluster_
_#       node    nodename ...    -- must match uname -n_
_node    u1_
_node    u2_

The / between the two ips above represent one beiing on U1 and the other being on U2. Last thing we need to do now is make the /etc/ha.d/haresources file and set the inside to look like this:

u1 10.0.5.150

This makes it so U1 will be our master node and will be assigned our virtual IP, at this point start or reset heartbeat, and then run ip a on U1 and you should see your new virtual IP! This took me a while took, for an embarassing reason. I wrote local0 in the .cf file as local10 and that cause it not to be able to run. With this done, we need to install media wiki now!

# Media Wiki

Heading back over to our web01 and web02 boxes make sure to run these commands:

**cd /var/www/html**

**wget https://releases.wikimedia.org/mediawiki/1.35/mediawiki-1.35.0.tar.gz**

This is the directory where wr are going to be installing MediaWiki, while wget fetches the package for us, next we need to extract the contents  fo the archive with the tar command:

**tar xf  mediawiki*.tar.gz **

**mv mediawiki-1.35.0/* /var/www/html/**

With that done, we should be able to install our MediaWikis. Also! I should mention I will be running the installations on the xubuntu-lan box!The installation is quite simple, I just navigate to 10.0.5.100/mw0config/index.php and it takes me through the installation process, I go through until it asks for me for a database host, here is where I go back to U1 and begin creating a database and user:

**CREATE USER 'mediauser'@'%' IDENTIFIED BY 'password';**

**CREATE DATABASE mediawikitrue;**

**GRANT ALL PRIVILIEGES ON mediawikitrue.* TO 'mediauser'@'%';**

With this done, I simply put that information where needed for the installation. For now, I set my database at the IP 10.0.5.200 though. I then name it Web-01, create an admin user and complete my installation! I need to download the LocalSettings file, so I do and then scp it over to my web01 box and put it in /var/www/html. With this done, I go ahead and change the web icon.

Now for web02, I follow most of the steps above but when it comes to using the same database, it initially wants you to create a prefix for it, which I do, which allows me to name it web02 and get its own unique LocalSettings file which I also scp over. I go ahead and change the icon as well here, but also remove the prefix requirement. This allows me to use the same database but also write, read and use everything in the database! Only thing left is switch it over to 10.0.5.150 and test it and we are gold!

