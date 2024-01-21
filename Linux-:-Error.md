# Error
## E: Could not open lock file /var/lib/apt/lists/lock – open
```
(ukali㉿kali-pc)-[~]
└─$ apt update                    
Reading package lists... Done
E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)
E: Unable to lock directory /var/lib/apt/lists/
W: Problem unlinking the file /var/cache/apt/pkgcache.bin - RemoveCaches (13: Permission denied)
W: Problem unlinking the file /var/cache/apt/srcpkgcache.bin - RemoveCaches (13: Permission denied)
```
Solusi :

```
sudo rm /var/lib/apt/lists/lock /var/cache/apt/archives/lock /var/lib/dpkg/lock
sudo apt update -y && apt upgrade -y && apt dist-upgrade
```

Solusi 2 :
```
sudo rm /var/lib/apt/lists/* -vf
sudo apt update -y && apt upgrade -y && apt dist-upgrade
```

## E: Unable to locate package linux-headers-5.10.0-kali5-amd64
```
sudo apt update -y && apt upgrade -y && apt dist-upgrade 
```
Restart Komputer kemudian jalankan perintah berikut:
```
sudo apt install linux-headers-$(uname -r)
```


