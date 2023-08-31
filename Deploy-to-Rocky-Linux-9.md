# Deploy to Rocky Linux 9

1. update the operation system

```
$ sudo dnf update
$ sudo reboot
```

2. install Apache server
```
$ sudo dnf install httpd
$ sudo systemctl enable httpd
$ sudo systemctl start httpd
$ sudo firewall-cmd --permanent --add-port=80/tcp
$ sudo firewall-cmd --permanent --add-port=443/tcp
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --list-all
```

3. 