

Powershell commands for using pool.ntp.org for NTP server: 

```
w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /reliable:yes /update

Restart-Service w32time

w32tm /resync /force
```