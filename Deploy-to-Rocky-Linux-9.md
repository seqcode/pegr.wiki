1. Set a FQDN (Fully Qualified Domain Name) 
```
$ hostnamectl set-hostname vesta.cac.cornell.edu
$ hostname
```

2. update the operation system
```
$ sudo dnf update
$ sudo reboot
```

3. install Apache server
```
$ sudo dnf install httpd
$ sudo systemctl enable httpd
$ sudo systemctl start httpd
$ sudo systemctl status httpd
$ sudo firewall-cmd --permanent --add-port=80/tcp
$ sudo firewall-cmd --permanent --add-port=443/tcp
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --list-all
```

Create a httpd configure file /etc/httpd/conf.d/vesta.conf
```
<VirtualHost _default_:80>
ProxyRequests Off
ProxyPreserveHost On
ProxyPass /pegr http://localhost:8081/pegr
ProxyPassReverse /pegr http://localhost:8081/pegr
RedirectMatch ^/$ /pegr/
</VirtualHost>
```

Allow Apache to make outbound connections
```
$ sudo /usr/sbin/setsebool -P httpd_can_network_connect 1 
```

4. add SSL cert
```
$ sudo dnf install mod_ssl
```
Update /etc/httpd/conf.d/ssl.conf
```
RewriteEngine On
RewriteCond %{HTTPS} !=on
RewriteRule ^(.*) https://%{HTTP_HOST}$1 [R,L]

...
<VirtualHost _default_:443>
DocumentRoot "/var/www/html"
ServerName xxx.xxx.edu:443
ServerAlias xxx.xxx.edu

ProxyRequests Off
ProxyPreserveHost On
 
ProxyPass /pegr ajp://localhost:8081/pegr
ProxyPassReverse /pegr http://localhost:8081/pegr

RedirectMatch ^/$ /pegr/

SSLCertificateFile /etc/pki/tls/certs/xxx.cer
SSLCertificateKeyFile /etc/pki/tls/private/xxx.key
SSLCertificateChainFile /etc/pki/tls/certs/xxx_interm.cer

...

</VirtualHost>
```

5. configure CILogon

6. install Java
```
$ sudo dnf install -y java-11-openjdk

```



7. install MariaDB
```
$ sudo dnf install mariadb-server
$ sudo systemctl start mariadb
$ sudo systemctl status mariadb
$ sudo systemctl enable mariadb
```
Secure MariaDB by running 
```
$ sudo mysql_secure_installation
```
The first step asks for the root password, which hasn’t been set so we’ll press ENTER as it recommends. Next, we’ll be prompted to set that root password. Type Y then ENTER to enter a password for the root database user, then follow the prompts. After updating the password, we will accept all the security suggestions that follow by pressing y and then ENTER. This will remove anonymous users, disallow remote root login, remove the test database, and reload the privilege tables.

Import pegr database and create user in Mariadb

```
mysql -u root -p
```

```
> CREATE DATABASE pegr;
> CREATE USER 'pegr'@'localhost' IDENTIFIED BY '<MY_PASSWORD>';
> GRANT ALL PRIVILEGES ON pegr.* TO 'pegr'@'localhost';
> FLUSH PRIVILEGES;
```

Import the database, e.g. the startup databas from https://github.com/seqcode/pegr/tree/master/sample_files 
```
$ mysql -u pegr -p pegr < pegr_timeStamp.sql
```

8. deploy PEGR 
```
$ mkdir /usr/local/pegr
$ mkdir /usr/local/pegr/files
```

Copy pegr.war here and set up pegr configure files.
```
$ nano /usr/local/pegr/pegr-config.properties
```
Set up pegr service
```
$ nano /usr/lib/systemd/system/pegr.service
```
And add the following 
```
[Unit]
 Description = Java Service
 After=network.target
[Service]
 SyslogIdentifier=pegr
 Type = simple
 SuccessExitStatus=143
 ExecStart = /usr/bin/java -Dserver.port=8081 -Dhttp.proxyPort=80 -Dgrails.env=prod -jar /usr/local/pegr/pegr.war
[Install]
 WantedBy=multi-user.target

```
Enable the pegr service
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now pegr.service
$ sudo systemctl status pegr.service
```


