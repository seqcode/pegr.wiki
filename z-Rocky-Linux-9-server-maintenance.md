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

Go to pegr website, and check if everything is fine. On the server, you can check individual services including pegr, httpd and mariadb.

```
$ sudo systemctl status pegr

$ sudo systemctl status https

$ sudo systemctl status mariadb

```

### How is pegr.service configured?

See the Section 8 [here](https://github.com/seqcode/pegr/wiki/Deploy-to-Rocky-Linux-9). Once the pegr service is set up, you can run "systemctl status/start/stop/restart pegr".


### How to check the auto-sync between production and dev


### Where does the automatic database backup go? When does it activate?



### How to restore PEGR using database backup



### Where is CILogon configuration details located?

See details [here](https://github.com/seqcode/pegr/wiki/CI-Logon).