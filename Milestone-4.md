# Install Dependencies

```
sudo snap install powershell --classic
pwsh
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```


### Run Script

```
Connect-VIServer -Server 192.168.3.219
$vm = Get-VM -Name "<name of the vm you want to clone>"
$snapshot = Get-Snapshot -VM $vm -Name "<name of the base snapshot from before>"
$vmhost=Get-VMHost -Name "192.168.3.219"
$ds = Get-DataStore -Name "datastore1"
$linkedClone = "{0}.linked" -f $vm.name
$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name "<name of the base>" -VM $linkedvm -VMHost $vmhost -Datastore $ds
$newvm | New-Snapshot -Name "Base"
$linkedvm | Remove-VM
```