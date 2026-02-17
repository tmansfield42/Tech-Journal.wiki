

Powershell commands for using pool.ntp.org for NTP server: 

```
w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /reliable:yes /update

Restart-Service w32time

w32tm /resync /force
```

# Configuring SSO

In vCenter, go to: Administration->Single Sign On->Configuration and add your AD domain

<img width="1871" height="746" alt="image" src="https://github.com/user-attachments/assets/8d231ab0-bfa3-4332-a87b-1de33e277461" />
