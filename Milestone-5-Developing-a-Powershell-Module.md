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

Here is my final code: [Tech-Journal/SEC-480/modules/480-utils](https://github.com/tmansfield42/Tech-Journal/tree/main/SEC-480/modules/480-utils)

Next, create a config file and a driver.ps1 file to run the code in 480-utils.psm1


# Troubleshooting


In this lab I had an issue where I couldn't use PowerCLI in my VSCode environment. Everything seemed normal when I checked $env:PSModulePath as seen in the image below:

<img width="943" height="50" alt="image" src="https://github.com/user-attachments/assets/acacdb3e-1430-4f98-90f1-3e7835a48387" />

However, in the first line of the Powershell Module Path, I noticed it said /home/michael/snap/code/226/.local/share/powershell/Modules and when I searched my computer for where the PowerCLI module was located, I saw it was locaed in /home/michael/.local/share/powershell/Modules.


```Get-Module -ListAvailable VMware.PowerCLI | Select-Object -ExpandProperty ModuleBase```

<img width="1154" height="94" alt="image" src="https://github.com/user-attachments/assets/44df3a39-e32d-4536-8eff-38a4c84f6d54" />


My solution was simple, I just added ":/home/michael/.local/share/powershell/Modules" to the end of $env:PSModulePath via $profile:

(IN VSCODE)

```code $profile```

go to the new tab VSCode opens:
```

$env:PSModulePath = $env:PSModulePath + ":/home/michael/Tech-Journal/SEC-480/modules/480-utils" + ":/home/michael/.local/share/powershell/Modules"

```

Restart VSCode and you should be able to run PowerCLI in your VSCode environment!