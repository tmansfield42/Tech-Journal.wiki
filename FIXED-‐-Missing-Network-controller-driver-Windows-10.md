### Prologue
I recently purchased a new laptop from HP for my latter half of my college career. I initially wanted to install linux on this machine so I booted gparted live on the laptop and removed every system partition I could find (yes I know this is bad for the ssd) because Windows 11 came preinstalled. I installed linux but quickly realized that I will be using this for school and will be using this laptop as my only access to a computer for an extended period of time. I needed to swap back to windows so I could use all of my very legally obtained software that I use daily. Anyways, I used gparted again to remove everything on the system and when I swapped back to Windows 10, I couldn't connect to the internet. Not only that, I couldn't even see the available networks. This is how I fixed it.



# Solution
First, I went into the **Device Manager** and checked to see if my system recognized the hardware that I knew for a fact was there because during my time using linux, I was able to connect to the internet. I scrolled to Network adapters and saw a lot of different WAN miniports which I wasn't sure what they did. I continued scrolling to check the "Other Devices" tab and that's where I found the problem; Network Controller was listed and had a driver that was missing as in the image here. ![](https://github.com/tmansfield42/Tech-Journal/blob/main/drivernotfound.png)


Right click the Network Controller > Properties > Details using the drop down menu labeled "Property" scroll to "Hardware ids" ![](https://github.com/tmansfield42/Tech-Journal/blob/main/hardwareids.png)



