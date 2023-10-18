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




