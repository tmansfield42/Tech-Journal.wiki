# Summary

In this lab we continued to develop our custom powershell module with multiple new functions listed below:

[480-utils.psm1](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/modules/480-utils/480-utils.psm1)

```New-Network```

```Get-IP```

```Start-VM```

```Stop-VM```

```Set-Network```

# Documentaion Used
Some important documentation that I used was from PowerCLI vCenter documentation: https://developer.broadcom.com/powercli/latest/products/vmwarevsphereandvsan/


I used 

# Ansible ping

There wasn't any issues I had in this lab, just basic troubleshooting issues. To install ansible dependencies follow this link and you can perform a basic ansible ping by a simple ansible playbook here:

[fw-blue19-vars.txt](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/fw-blue19-vars.txt)

```ansible vyos -m ping -i fw-blue19-vars.txt --user vyos --ask-pass```


### If ssh/port 22 refused:

On vyos, enable ssh

```
configure
set service ssh port 22
commit
save
exit
```