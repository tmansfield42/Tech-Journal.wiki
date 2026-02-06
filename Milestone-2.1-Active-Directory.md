First, add the Windows Server 2019 ISO to esxi and create a VM with these specs:

<img width="887" height="636" alt="image" src="https://github.com/user-attachments/assets/1030630d-0307-427d-b9db-d123aec5c3dc" />


Choose install windows using english for language and keyboard load out. Select to install a new version of Windows server.

On the screen where you are prompted to set an admin password, use CTRL+SHIFT+F3 to enter audit mode.


Open a powershell prompt in Administrator mode and type ```sconfig```