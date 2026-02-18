# Builidng our own Powershell Module for ease of use & automation


### Install VSCode 

```sudo snap install code --classic```

### Create New Module Manifest (.psd1)

```
New-ModuleManifest -Path .\480-utils.psd1 -Author 'tmansfield42' -CompanyName 'Sec480' -RootModules '480-utils.psm1' -Description 'vsphere automation module for SEC-480'
```