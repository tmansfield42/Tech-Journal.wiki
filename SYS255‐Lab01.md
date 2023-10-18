# Lab Summary

In this lab we set up our vCenter environment so we can begin incorporating new boxes such as DHCP servers, Windows workstations, a firewall/default gateway, etc. vCenter is the centralized management utility for VMware, and is used to manage virtual machines. We configured our own firewall that separates each student's LAN from the class's SYS255 WAN. We also configured our Windows 10 Workstation to function within our LAN to communicate with the internet. 

# Process

When configuring an environment you need to make sure each box has correct network adapter settings. You must specify whether or not a box is going to be set on your LAN or WAN. 

1. Go to the settings page of your pfSense Firewall. Top right vertical dots "Actions" > "Edit Settings". Add a Network Adapter, put one on WAN and the other on your student LAN. 

![](https://github.com/tmansfield42/Tech-Journal/blob/images/fwsettings.png)

2. Power on the machine and once you reach the main menu you'll want to set up the network interfaces. Our interfaces should be assigned in the same order as they appeared in our VMWare configuration, namely the WAN should be associated with the first interface and the LAN should be associated with the second interface. 
![](https://github.com/tmansfield42/Tech-Journal/blob/images/psfense.png)

Select 1 to reassign Network Interfaces and follow the following steps:

-Do not configure VLANs now

-The WAN interface name should be changed to em0

-The LAN interface name should be changed to em1

-If prompted for an optional interface, just select <ENTER>

-If successful, your interfaces should look like this:

![](https://github.com/tmansfield42/Tech-Journal/blob/images/interfaces.png)

-When prompted to proceed, do so.

