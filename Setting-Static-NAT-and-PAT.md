In order to configure Static NAT and PAT it's important to understand how NAT and PAT are used in a network.
___
NAT masquerades our private (local) ip addresses such as 192.168.1.2 and 192.168.1.3 to one public facing IP address, it uses a NAT table to keep track of the translations it makes, but basically it allows clients to share one public IP address. 

NAT, used in tandem with PAT gives a source TCP port to the outgoing (local->open internet) packets so it can keep track of where packets should be routed to that come from the open internet. 

## Configuration

The goal is to configure Static NAT on a router to translate the web server's IP 10.0.0.2 to 50.0.0.1.


you can do this by running the following CLI inputs:

```



