### How to reboot the server

```
$ sudo reboot
```

### How to patch the system

Since it's always good to reboot the system after patching, coordinate a data and time beforehand.

```
$ sudo def update
```

### How to start pegr

```
$ sudo systemctl restart pegr
```

### How to check that all systems came back online

```
$ sudo systemctl status pegr

$ sudo systemctl status https

$ sudo systemctl status mariadb

```

Go to pegr website, and check everything is fine.

### How is systemctl status pegr configured?



### How to check the auto-sync between production and dev


### Where does the automatic database backup go? When does it activate?



### How to restore PEGR using database backup



### Where is CILogon configuration details located?