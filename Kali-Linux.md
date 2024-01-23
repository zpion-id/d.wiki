# Kali Network Repositories (/etc/apt/sources.list)

https://www.kali.org/docs/general-use/kali-linux-sources-list-repositories/

## Default Network Repository Value
```
deb http://http.kali.org/kali kali-rolling main contrib non-free
```

## Switching Kali Main Branch
Enabling the `kali-rolling` branch is done with the command:

```
kali@kali:~$ echo "deb http://http.kali.org/kali kali-rolling main contrib non-free" | sudo tee /etc/apt/sources.list
```

Enabling the `kali-last-snapshot` branch is done with the command:

```
kali@kali:~$ echo "deb http://http.kali.org/kali kali-last-snapshot main contrib non-free" | sudo tee /etc/apt/sources.list
```

Perubahan akan efektif setelah melakukan `sudo apt update`

# Install Kali Linux
* https://www.kali.org/docs/installation/hard-disk-install/
* https://influenzive.com/cara-install-kali-linux/