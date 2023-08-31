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
ProxyPass /pegr http://localhost:8009/pegr
ProxyPassReverse /pegr http://localhost:8009/pegr
</VirtualHost>
```

4. add SSL cert

5. configure CILogon

6. install tomcat
```
$ sudo dnf install -y java-11-openjdk
$ sudo useradd -r -d /opt/tomcat/ -s /sbin/nologin -c "Tomcat User" tomcat
$ wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.13/bin/apache-tomcat-10.1.13.tar.gz
$ sudo tar xf apache-tomcat-10.1.13.tar.gz -C /opt/tomcat --strip-components=1
$ sudo chown -R tomcat:tomcat /opt/tomcat/

```

Update the tomcat server configuration file
```
$ sudo nano /opt/tomcat/conf/server.xml
```
Disable the default connector
```
<!--
<Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
-->
```

Then add the following connector
```
<Connector secretRequired="false" 
               port="8009" 
               protocol="AJP/1.3" 
               tomcatAuthentication="false" 
               redirectPort="8443" 
               address="127.0.0.1"  
               allowedRequestAttributesPattern=".*"
               />

```


Define a service for tomcat

```
$ nano /usr/lib/systemd/system/tomcat.service
```
And add the following 
```
[Unit]
Description=Apache Tomcat Server
After=syslog.target network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat

ExecStart=/opt/tomcat/bin/catalina.sh start
ExecStop=/opt/tomcat/bin/catalina.sh stop

RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```
Enable the tomcat service
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now tomcat.service
$ sudo systemctl status tomcat.service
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
Set up pegr configure files.



```
$ sudo systemctl stop tomcat
```
Remove the default folders in /opt/tomcat/webapps/ and then move the pegr war file to tomcat
```
$ sudo mv pegr-0.1.war /opt/tomcat/webapps/pegr.war
```
Restart tomcat
```
$ sudo systemctl start tomcat
```
