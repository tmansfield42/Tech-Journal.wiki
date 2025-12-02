# Finding misconfigured file permissions 


### Finds SUID files 
```find / -perm -4000 -print 2>/dev/null```

### Finds globally writeable files

```find / -perm -o=w 2>/dev/null```

```find / -perm -o=w -not -path "/sys/*" -not -path "/proc/*" -name "s*" 2>/dev/null```

### find options 
syntax: ```find <directory like /etc> -perm <permission value> -not -path "<directory>/*"``` 

```-type f``` lists only files 






