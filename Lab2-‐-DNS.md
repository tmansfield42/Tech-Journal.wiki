# Lab Summary 

In this lab we set up the DNS Server for our environment. The main objective of this lab is to understand how DNS works and why it's important. We also set up Active Directory in our environment!

# Process

1. **TAKE A SNAPSHOT** Make sure your ad01 virtual machine is connected to your LAN. Refer to [Lab 1](https://github.com/tmansfield42/Tech-Journal/wiki/Lab-1-%E2%80%90-Environment-Setup) for guidance on this. Once this is done, start the virtual machine and choose a strong Administrator password. This local password will end up being the Domain Administrator password. 

***

2. Change the network configuration settings with the following configurations: (refer to [Lab 1](https://github.com/tmansfield42/Tech-Journal/wiki/Lab-1-%E2%80%90-Environment-Setup) for guidance on this).

IP Address:  10.0.5.5

Netmask: 255.255.255.0

Gateway 10.0.5.2 (Make sure fw01 is running).

DNS 10.0.5.2

***
3. Change the computer name to ad01-yourfirstname, after rebooting your Local Server Settings should look like this:

![](https://github.com/tmansfield42/Tech-Journal/blob/images/serversetings.png)

***

4. Just to check, ping 8.8.8.8 (google's DNS) to make sure you have external internet access. If you don't, it likely means that either your machine isn't on the LAN, ad01 isnt connected to the default gateway/firewall/fw01 properly (check with step 2), or your fw01 machine wasn't properly setup in steps 1-3 in [Lab 1](https://github.com/tmansfield42/Tech-Journal/wiki/Lab-1-%E2%80%90-Environment-Setup)

***

5. Open Server Manager.  From the Manage menu, Select Add Roles and Features

![](https://github.com/tmansfield42/Tech-Journal/blob/images/adddsroel.png)

The following screenshots will show only those screens where non-default configuration is required.

Select **Active Directory Domain Services->Add Features**.  Pick Active Directory Domain Services: ![](https://github.com/tmansfield42/Tech-Journal/blob/images/adds%20role.png)



![](https://github.com/tmansfield42/Tech-Journal/blob/images/rolecreations.png)

**Choose the restart destination server option, and select yes on the confirmation dialog.**



After installation, we need to configure our server to be the primary domain controller for our domain (yourname.local).  Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system.

![](https://github.com/tmansfield42/Tech-Journal/blob/images/promotion.png)

***

6. We are going to create a new forest.  Name this forest yourname.local, where **yourname** is your first name. Enter a DSRM password.  This password is used to recover the directory in case of error.  You would use it in production if things went terribly wrong.

![](https://github.com/tmansfield42/Tech-Journal/blob/images/domaindeployment.png)

***

7. After rebooting the system you can now login as your Domain Administrator with credentials in your Active Directory compared to your Local Administrator account where the credentials are stored on only that computer. 


After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat.  Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server. 

*** 

8. Currently, you cant ping fw01 using its name (i.e. you cant type "ping fw01-firstname", it'll only work if you use fw01-firstname's IP address). This means we have to make a DNS record for our server to look back on. Doing this will allow us to write "ping fw01-firstname" where our server will check it's records, find that fw01-firstname's record has an associated IP address of 10.0.5.2 and therefore ping this IP address. These records translate names such as google.com, amazon.com, etc. into IP addresses. 


**Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu**

![](https://github.com/tmansfield42/Tech-Journal/blob/images/dnsmanager.png)


**Find and expand the forward lookup zone for your new domain**

![](https://github.com/tmansfield42/Tech-Journal/blob/images/frwrdrcd.png)

**You should have an entry for ad01.yourname.  This allows you to ping ad01 by hostname and/or domain name.  We are going to add an entry for fw01**

**From the DNS Manager, select New Host (A or AAAA name):**

![](https://github.com/tmansfield42/Tech-Journal/blob/images/NEWRDOCE.png)

**Add a reference to fw01, go ahead and check "Create associated (PTR) record"**

***
9. **When your host is added, the capability to resolve a host by its hostname is enabled.  The reverse is not true.  We cannot get a hostname by IP address until we create a reverse lookup zone.**

Add a new zone: 

![](https://github.com/tmansfield42/Tech-Journal/blob/images/rvz.png)

![](https://github.com/tmansfield42/Tech-Journal/blob/images/lookupzone.png)

**Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying fw01's properties from step 8**

***

10. **Go to AD DS on the left menu, right click AD01-FIRSTNAME and click Active Directory Users and Computers. Under yourname.local > Users, right click and click New > User

Create the User and make sure that password never expires

In Users, right click your new user and add click Add to group. Add them to "Domain Admins" group. This will make this user have elevated privileges.  

***

11. In your workstation, change the network configuration settings' DNS to 10.0.5.5 (your ad01 IP address). This makes it so your workstation can resolve the names within your environment (in other words when you change this setting you'll be able to write "ping fw01-firstname" from your workstation). We're going to add the workstation to yourname.local domain. **MAKE SURE THERES A PTR RECORD FOR YOUR WORKSTATION IN AD01**

![](https://github.com/tmansfield42/Tech-Journal/blob/images/domainadd.png)


