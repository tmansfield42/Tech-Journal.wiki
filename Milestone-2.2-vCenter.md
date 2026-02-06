On MGMT1, you will need to change your IPv4 settings use your domain controller as DNS server with a search domain of yourname.local

<img width="587" height="279" alt="image" src="https://github.com/user-attachments/assets/7875b91a-f17d-490f-aff6-53adaaed66d4" />

add esxi host to /etc/hosts

<img width="359" height="76" alt="image" src="https://github.com/user-attachments/assets/5cf2237c-768f-455d-b905-c1a79a0375ee" />


Ensure your ESXI host is synched to ntp.org Host->manage>time & date> NTP Server: pool.ntp.org. Ensure ntpd service is set to start/stop with host.

<img width="973" height="447" alt="image" src="https://github.com/user-attachments/assets/6e8eafed-170f-4fed-9b5b-b887160df8ce" />


On MGMT1 - Mount your VCSA ISO by ensuring xubuntu machine is set to host device and then add a new CD/Drive. In the 2nd CD/Drive add in the VCSA ISO and ensure that your CDROM is connected. Restart the xubuntu machine and boot to xubuntu. This will mount the drive. Once mounted you can navigate to /media/user/VMWare VCSA/vcsa-ui-installer/lin64 

```cd /media/michaelVMWare VCSA/vcsa-ui0installer/lin64```

```./installer --no-sandbox```

This will prompt the UI installer to run and you can begin the installation. Choose default options but ensure that you choose **Thin Disk** when promtped with the checkbox.

<img width="1306" height="636" alt="image" src="https://github.com/user-attachments/assets/c7172467-108b-4d85-bab6-dec01cbe9278" />



<img width="962" height="640" alt="image" src="https://github.com/user-attachments/assets/9b898b56-2387-4386-8ccd-abd1e58401a4" />

<img width="975" height="663" alt="image" src="https://github.com/user-attachments/assets/a003fd4a-b4be-43a1-9f4c-161508d319a5" />


Lastly, just create a  default vcenter domain & admin ```administrator@vsphere.local``` is a good default






