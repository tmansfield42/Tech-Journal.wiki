# Builidng our own Powershell Module for ease of use & automation


### Install VSCode 

```sudo snap install code --classic```

### Create New Module Manifest (.psd1)

```
New-ModuleManifest -Path .\480-utils.psd1 -Author 'tmansfield42' -CompanyName 'Sec480' -RootModule '480-utils.psm1' -Description 'vsphere automation module for SEC-480'
```
create the .psm1 file
```touch 480-utils.psm1```

### In VSCode


Go back two directories and type

```code .```

in VSCode go to 480-utils.psm1 and cd./modules

### Append your github path to the end of $env:PSModulePath

```code $profile``` and write ``` $env:PSModulePath = $env:PSModulePath + ":/home/michael/Tech-Journal/SEC-480/Modules" ```

### Import 480-utils

```Import-Module '480-utils' -Force```

Now, you can run commands, functions, etc. that you create in the 480-utils.psm1 file. I created a function as so:


```
function 480Banner(){

Write-Host "hello"

}
```

and typing ```480Banner``` after importing the module, it returned "hello"


Next, create a config file and a driver.ps1 file to run the code in 480-utils.psm1
