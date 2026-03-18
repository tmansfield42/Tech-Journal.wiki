SSH into fw-blue19 and type ```show configure``` and you get the skeleton of vyos' config template that you can use for config.boot.j2


___



**First, create these files**: [vyos-config.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/vyos-config.yml) , [config.boot.j2](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/files/vyos/config.boot.j2) and ensure [fw-blue19-vars.txt](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/inventories/fw-blue19-vars.txt) is up to date


Based off of the skeleton template you got from vyos, you can input the variables directly into it, such as wan_ip and lan_ip as I did in config.boot.j2.



# Troubleshooting


One thing to pay attention to is the indents and how you structure your vyos-config.yml file. I had a lot of trouble getting the playbook to actually execute because I had so many spacing errors.


