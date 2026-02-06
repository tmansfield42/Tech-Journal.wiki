First, add the Windows Server 2019 ISO to esxi and create a VM with these specs:

<img width="887" height="636" alt="image" src="https://github.com/user-attachments/assets/1030630d-0307-427d-b9db-d123aec5c3dc" />


Choose install windows using english for language and keyboard load out. Select to install a new version of Windows server.

On the screen where you are prompted to set an admin password, use CTRL+SHIFT+F3 to enter audit mode.


Open a powershell prompt in Administrator mode and type ```sconfig```

<img width="716" height="438" alt="image" src="https://github.com/user-attachments/assets/f3036f30-5f92-4a58-82a6-ffdf2da1fcde" />


Select 5: Change to manual windows updates
Select 9: Change timezone to Eastern
Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)
This is going to take multiple reboots, continue rebooting, searching for more updates and installing until no more updates are found. This will take hours (plural).


Once you are done updating, install VMWare tools by going to the host console, click the cog in the top right -> guest OS -> install vmware tools, this mounts to VM, then run in OS. Go to File Explorer > VMTools > setup64 


Next we are going to sysprep this machine. Run these commands:


```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

```
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
```


```
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

Once sysprep is complete, take a snapshot and set up basic network settings:

<img width="605" height="154" alt="image" src="https://github.com/user-attachments/assets/fe35c7df-557f-4cb0-8fca-966fc60d346c" />

