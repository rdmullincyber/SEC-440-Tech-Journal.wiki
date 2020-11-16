# Project 10 Reflections

The first major thing that I needed to do when starting this lab was to head on over to my xubuntu-lan box. When in my box, I needed to make a configuration change, and that was to change my search domain to my new ADDS Domain of ryan.local, as well as use the IP of my ADDS for my DNS, which is 10.0.5.5! With that done, I can proceed and get LDAP truly started, as well as a Wireshark instance. To do so, I ran this command.

```Bash
sudo apt update
sudo apt install jxplorer
sudo apt install wireshark
sudo wireshark
```

With these commands, not only do I have a wireshark instance which can begin to sniff out packets on my network, but also I can use Jxplorer to show off a LDAP connection. To do so I click on the file tab in the upper left hand corner and then click connect. Once that a window should pop up where I can begin typing in information to get LDAP to work. I set my host as 10.0.5.5, my port as 389, which is the default port for LDAP connections. My Base DN as DC=RYAN,DC=Local, which is the domain I am currently on. The securit level of User + Password as well as my username for this task, which is ryan.mullin-user@ryan.local. My password was also put inside here. Once that is done I made sure my wireshark was capturing the packet traffic and then I proceeded to connect, and when I did LDAP packets were going through. Once I saw so, I stopped the capture and then proceeded to filter only LDAP packets. After that I went to look at the secure stream of the first packet and lo and behold my password was right there, which is pretty terrifying.

With that done, we need to fix this, but how? First things first, I headed back onto my ADDS box where I proceeded to install Certificate Authority services onto my server, this was all done through the GUI to make it as easy as possible for me. Once I was done with that, I went into the the search bar and typed in run. Inside the run bar I typed in mmc.exe. Inside of this window I navigated to file and then Add/Remove Snap, where I added in my group policy management editor. Once I added it though, it needed a group policy object, where I just choose my default domain policy. Once finished with that, I could navigate to my Security Options under my Computer Configuration. I needed to search for two things here, LDAP server signing requirements and LDAP client signing requirements. Once I found both I clicked on them and changed it so the policy was set to require signing, to make LDAP more secure. Once done with that, I exited out and opened up notepad. I needed to create a .inf file to be used to create a Certificate request file. This is what my inf file ended up looking like.

```TXT
[Version]
Signature=”$Windows NT$
[NewRequest]
Subject = “CN=WIN=J7M69M3KRCB.RYAN.LOCAL” 
KeySpec = 1
KeyLength = 2048
Exportable = TRUE
MachineKeySet = TRUE
SMIME = False
PrivateKeyArchive = FALSE
UserProtected = FALSE
UseExistingKeySet = FALSE
ProviderName = “Microsoft RSA SChannel Cryptographic Provider”
ProviderType = 12
RequestType = PKCS10
KeyUsage = 0xa0
[EnhancedKeyUsageExtension]
OID=1.3.6.1.5.5.7.3.1 ; this is for Server Authentication
[RequestAttributes]
CertificateTemplate = KerberosAuthentication
SAN=”dns=WIN=J7M69M3KRCB.RYAN.LOCAL”
```

With that taken care of, we can begin a certificate request.

```Powershell
certeq -new DCReq.inf request.req
```

This creates my request which can be used immediately after to submit for an actual certificate, due to my ADDS being a CA. Afterword, I accepted the certificate just in case I needed to.

```Powershell
certreq -submit request.req
certreq -accept request.req
```

With the certificates done, I sent it over to my xubuntu-lan box where I needed to add it to my trusted Server Certificates in Jxplorer. However to do this I need to run it as sudo which just running the command as sudo didnt work for me, so I need to run **xhost +** first in order to get it to be run as sudo. Once I did that I proceeded to go into the security tab of Jxplorer and added my CA. With that done I made a new connection, this time pointing to the FQDN of my ADDS, port 636 for TLS, and using SSl + USER + Password for my security level. I began capturing packet traffic on wireshark, made the connection and got my TLS traffic to be captured!