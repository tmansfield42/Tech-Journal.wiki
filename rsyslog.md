### This entry describes how to install a rsyslog client & server.

It will be step-by-step format, starting with the rsyslog server

## Server

Step 1: Configure the firewall to allow UDP & TCP traffic through port 514 

```firewall-cmd --add-port=514/TCP --permanent```

```firewall-cmd --add-port=514/UDP --permanent```

```firewall-cmd --reload```

```firewall-cmd --list-all```