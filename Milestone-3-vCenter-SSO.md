

Powershell commands for using pool.ntp.org for NTP server: 

```
w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /reliable:yes /update

Restart-Service w32time

w32tm /resync /force
```

# Configuring SSO

In vCenter, go to: Administration->Single Sign On->Configuration and add your AD domain and michael.local to Identity Sources

<img width="1871" height="746" alt="image" src="https://github.com/user-attachments/assets/8d231ab0-bfa3-4332-a87b-1de33e277461" />

<img width="1460" height="569" alt="image" src="https://github.com/user-attachments/assets/3b0edd1e-cf9e-42e9-b674-9a5d935a5164" />

Reboot your vCenter Server

Ensure your michael-adm@michael.local user is added under Administration->Single Sign On->Users and Groups > Groups to the Administrators role

<img width="1528" height="710" alt="image" src="https://github.com/user-attachments/assets/cfbb8139-3594-4487-bd01-935d02b09839" />



