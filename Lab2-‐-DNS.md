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

