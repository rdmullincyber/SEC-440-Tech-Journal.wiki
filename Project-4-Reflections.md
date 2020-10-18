# Federated Identity Project

## 10/15/20

### Accessing AWS Instance

Starting off this project, I navigated over to my AWS Management Console. I have never used AWS before but I have seen how incredibly helpful it can be, so I am glad to be learning it for the first time. A video tutorial was provided to us to show us how to get a EC2 AWS instance up and running, which I followed very closely.

From the AWS Educate web page, I log on and make my way to the my classrooms section in order to find SEC440. Once there I click on it and navigate to find my way to the AWS Management Console. From there, I click on the Launch a Virtual Machine link, where I have the opportunity to choose a free tier Amazon Machine Image. I decided to choose Ubuntu 18.04 as this is the one I am the most familiar with at this point. Once done, I choose a t2.micro instance type, allow for an auto-assigned IP from the instance details page, add 8GB of storage to my instance, and then make a new Security group for HTTPS and HTTP as seen below.

At this point I can now launch my instance, however before doing so, I needed to create a new keypair in order for me to be able to SSH into my instance. I go ahead and create a Key Pair named SEC440.pem, I then download it and place it into my C:/SEC 440 folder. With that complete, I need to go ahead now and SSH into my instance. To do this, I open up the command prompt on my Local Machine and begin to navigate to my SEC 440 folder mentioned previously. Once inside the folder, I then need to run an ssh command, it should look something like this:

```Command Prompt
ssh ubuntu@ec2-3-83-45-187.compute-1.amazonaws.com -i SEC440.pem
```

I however encountered an issue here, it would not let me run this due to it having too many users on my Local Machine have access to the SEC440.pem folder. To do this, all I needed to do was go to the properties of the folder, go to the advanced security options, and make it so that my main user is the only user who has full control of the SEC440.PEM file as well as ownership of the file. It looked something like this:

With that taken care of, I was able to fully get into my AWS instance. I am going to be using Wordpress as my application so lets get started with that.

### LAMP Stack

Time to do one of my favorite things! Setting up the LAMP stack! I just got done with this previously in my previous LAB but I will just go over some of the basic tasks I needed to do for old time sake.

As always, I make sure my instance is up to date by running:

```bash
sudo apt update sudo 
apt install apache2
```
Once done with that, we need to allow specific ports to be open up to enable HTTP/HTTPS traffic, we do this with:

```bash
sudo ufw allow in “Apache Full”
```
I then went ahead and tested to see if I had access to my apache web page, by typing in my private IPv4 address of 3.83.45.187, and it is working!

Next is mysql, we have to follow the steps of not only installing mysql, but running the secure installation as well so I can set my root password as well as other security controls. However, once done with these commands, we are done with mysql for right now:

```bash
sudo apt install mysql-server
sudo mysql_secure_installation
```

For PHP we will follow this command to install php, as well as some helper packages so that PHP code can run under the Apache server and use the mysql database:

```bash
sudo apt install php libapache2-mod-php php-mysql
```

We have to do some slight configurations at this point, we need to change the apache directory configuration file, ** dir.conf ** in order to have it point to my php index page first, once I did that, I just reset apache2 and made sure its status was still good.

The next order of business was to create a new folder under ** /var/www ** for my wordpress site, which I simply named wordpress, by running this command:

```bash
sudo mkdir /var/www/wordpress
```

With that done, I changed ownership of the folder as well as the permissions to fit my instances current user, since I am the only one accessing this it normally isn't an issue but it is good practice.

However, I didn't decided to make my own virtual host file, and opted to just use the 000-default.conf file for an easier time, when inside of here, I needed to set up a few new configurations for my upcoming wordpress site. For right now though, the only thing I did was change my DocumentRoot to be at /var/www/wordpress, as well as adding this to make sure it will always use my new directory:

```
<Directory /var/www/wordpress/>
	AllowOverride ALL
</Directory>
```

Now that I am finished I need to enable the file by using the a2ensite commands, as well as running a configuration test:

```Bash
sudo a2ensite 000-default.conf
sudo apache2ctl configtest
```

With this done, I reset my apache page, made a info.php page under /wordpress, and everything is working fine!

#Self-Signed SSL Certificate

We want to be able to use HTTPS for our website, and to do this we need to create our own SSL certificate for Apache. I have actually been needing to do this recently, due to my tutoring position at smartspace, I have been able to get a nice refresher on a lot of topics I have not touched in quite some time. To start off, we need to create our self signed key using OpenSSL in a single Command. I will show the command and explain each part afterwords:

```Bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache/selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt
```

openssl is used to create and manage anything with OpenSSL, req specifies what type of certificate that being x.509, as it allows us to make a self-signed certificate instead of generating a request. nodes tells OPenSSL to skip the secure our certificate with a passphrase, as we do not need to send it over, -days 365 signifies that it will be valid for 365 days. -newkey rsa:2048 specifies we want to generate a new certificate and a new key at the same time using the RSA 2048 encryption. keyout and out tell OpenSSL where to place the private key and certificate we are writing.

Once the command is input, we need to fill out some prompts, these mostly do not matter with the exception of the one asking for our common name, here is where I put the ip address mentioned earlier, 3.83.45.187. With that done both files are configured and we need to configure Apache to use ssl.

To do this we needed to open the default-ssl.conf file, and add a few new lines to it:

```
ServerName 3.83.45.187
SSLCertificateFile  /etc/ssl/private/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```
I also went back to my 000-default.conf file and added a permanent redirect to my https site, it looked something like this:

```
Redirect  permanent "/" "https://3.83.45.187/"
```

At this point I also changed my firewall settings a little bit, I did this by disabling Apache, as I already had Apache Full, and it would just be redundant.

In order to enable our changes in apache, we need to run a few commands to allow SSL, mod headers, virtual hosts and our ssl-params conf file, it looked something like this:

```Bash
sudo a2enmod ssl 
sudo a2enmod headers
sudo a2ensite default-ssl
sudo a2enconf ssl-params
sudo apache2ctl configtest
```

Everything came back alright, and with that I reset Apache once again. I navigated to my apache page and I was able to get my certificate to show and browse using HTTPS! Now for wordpress.

### Installing wordpress

Our first task is making the databases, as I do not like wordpress, I went with very simple configurations to make this as easy as possible for me. I opened up mysql and created the wordpress database by running this command:

```mysql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
GRANT ALL ON wordpress.* TO 'wordpressuser'@'localhost' IDENTIFIED BY 'password';
```
With that done, I made sure to flush privileges afterwards to ensure that my changes remained, Now, I need to install more php extensions to have php and wordpress work together.

```Bash
sudo apt install php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip
```

After this, I reset apache and since I already made a change to my 000-default.conf file to allow .htaccess files, All Ineed to do is run a command to allow wordpress permalink features.

```Bash
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2
```

Now time to install wordpress, I navigated to the /tmp directory and then curl’d the latest wordpress version. Afterwards, I extracted the file, add a dummy htaccess file, copy over the sample configurations to the wp-config, made an update directory and then transferred it over to my /var/www/wordpress directory:

```Bash
curl -O https://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
touch /tmp/wordpress/.htaccess
cp /tmp/wordpress/wp-config-sample.php /tmp/wordpress/wp-config.php
mkdir /tmp/wordpress/wp-content/upgrade
sudo cp -a /tmp/wordpress/. /var/www/wordpress
```
Once done, I changed ownership of my directory to be www-data as this is the user that the apache web server runs as, and then set the correct permissions on the wordpress directories. Once done, I set up salt values to put into my wp-config.php, I got them by running this command, and then putting them within my wp-config.php file. Also at this point defined my DB name, user and password for to allow wordpress to access my database:

```
curl -s https://api.wordpress.org/secret-key/1.1/salt/
sudo nano /var/www/wordpress/wp-config.php
define('DB_NAME', 'wordpress');
define('DB_USER', 'wordpressuser');
define('DB_PASSWORD', 'password');
define('FS_METHOD', 'direct');
```

With that done, I reset apache one last time and navigated to my website where I saw the wordpress installation waiting for me! I set up wordpress, made post and then proceeded to look up how to get single sign on to work.

### Discord OAuth

First things first, under the dashboard I need to go to the plugins tab and then click on add new plugins. Once inside, I need to search for the OAuth client, it should be the one that also mentions single sign on. Once downloaded, I now have a miniOrange tab on my dashboard.I clicked on and it then searched for Discord. Upon doing so, I am bourhg to a configuration page where it asks for various parameters such as Client ID and Client Secret.

To get this I needed to navigate to discords developer console page at:
https://discordapp.com/developers/applications/

Once I logged in, I clicked on the new application button in the upper right hand corner, and enter the name OAuth. WHen created it brings me to a page that contains the Client ID and the Client Secret information I need for OAuth on my wordpress server. I copy the parameters over ensuring that Oauth knows the information for discord. However, discords needs the redirect URL from OAuth on wordpress, which it luckily provides, so I copy that on over into the OAuth2 section of my developer window for discord.

With that, I save my configurations and click on the test configuration button, in which everything worked! My next step is for attribute mapping, I click on the tab near the top of the screen and then select the username attribute for discord. I save the settings and then go to the appearance tab on my wordpress dashboard. The only task needed here is to put in my OAuth single sign on widget at the bottom of my page, and with that I am able to test to see if it works, which it does! With that done my configuration for the lab is complete.

 







