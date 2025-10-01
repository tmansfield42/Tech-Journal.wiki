In this lab we did some password guessing using resources like CEWL and rsmangler and utilitzed hydra to bruteforce password guessing attempts.


# Cewl

Cewl is a custom wordlist generator that parses websites and creates a custom wordlist based on the things it finds, curated towards the content of the website. We used certain parameters to prevent it from including words like "The" and "and":

```cewl -m 4 http://10.0.5.21/bios/samwise -w samwise.txt```

Then, we manually parsed this file looking for unique password-esque words. For example, exluding words like "before" and keeping words like "Peregrin". This list of words ended up being between 10-30 entries long for this lab's purposes.


# Rsmangler

This tool doesn't work under our given setup with proxmox. Typically when trying to use rsmangler, the VMs resources are overloaded to the point that the OOM (Out Of Memory killer) kills the process that is eating up resources. In this case that process is rsmangler. 

The ```zsh:  killed``` error can be caused by your computer's screen locking, if you disable the services that cause inactivity logouts or timed logouts in general and you still recieve this error when running a resource intensive program, it's likely the OOM taking action. 


