First, add the Windows Server 2019 ISO to esxi and create a VM with these specs:

<img width="887" height="636" alt="image" src="https://github.com/user-attachments/assets/1030630d-0307-427d-b9db-d123aec5c3dc" />


Choose install windows using english for language and keyboard load out. Select to install a new version of Windows server.

On the screen where you are prompted to set an admin password, use CTRL+SHIFT+F3 to enter audit mode.


Open a powershell prompt in Administrator mode and type ```sconfig```

<img width="716" height="438" alt="image" src="https://github.com/user-attachments/assets/f3036f30-5f92-4a58-82a6-ffdf2da1fcde" />


**Select 5**: Change to manual windows updates

**Select 9**: Change timezone to Eastern

**Select 6**: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)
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


Rename your computer to something like DC1-michael 

Powershell: ```Rename-Computer -NewName "Computer Name"```


Now we are going to configure active directory via ssh. These are just powershell commands so you can do them through powershell as well.

### Configure Active Directory with Powershell


```


Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Install-ADDSForest `
    -DomainName "michael.local" `
    -DomainNetBIOSName "MICHAEL" `
    -InstallDns:$true `
    -SafeModeAdministratorPassword (ConvertTo-SecureString "PASSWORD" -AsPlainText -Force) `
    -Force:$true

Install-WindowsFeature -Name DNS -IncludeManagementTools

Add-DnsServerPrimaryZone -Name "michael.local" -ReplicationScope "Forest"

Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"

Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "michael.local" -IPv4Address "10.0.17.3" -CreatePtr
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "michael.local" -IPv4Address "10.0.17.2" -CreatePtr
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "michael.local" -IPv4Address "10.0.17.100" -CreatePtr

Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.michael.local"

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0

Enable-NetFirewallRule -DisplayGroup "RDP"

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "UserAuthentication" -Value 0

Install-WindowsFeature -Name DHCP -IncludeManagementTools

Add-DhcpServerInDC -DnsName "dc1.michael.local" -IPAddress 10.0.17.4

Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\ServerManager\Roles\12' -Name "ConfigurationState" -Value 2


Add-DhcpServerv4Scope `
    -Name "480-WAN Scope" `
    -StartRange 10.0.17.101 `
    -EndRange 10.0.17.150 `
    -SubnetMask 255.255.255.0 `
    -State Active

Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsDomain "michael.local"
Restart-Service DHCPServer

# Create adm user
New-ADUser `
    -Name "michael-adm" `
    -SamAccountName "michael-adm" `
    -UserPrincipalName "michael-adm@michael.local" `
    -AccountPassword (ConvertTo-SecureString "PASSWORD" -AsPlainText -Force) `
    -Enabled $true `
    -PasswordNeverExpires $true `
    -ChangePasswordAtLogon $false

Add-ADGroupMember -Identity "Domain Admins" -Members "michael-adm"
Add-ADGroupMember -Identity "Enterprise Admins" -Members "michael-adm"
Add-ADGroupMember -Identity "Schema Admins" -Members "michael-adm"
```

