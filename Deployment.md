The Quick-start instruction in [README.md](https://github.com/seqcode/pegr/blob/master/README.md) shows how to run PEGR for development usually on a local machine. However, the deployment of PEGR to a production server involves different steps. The deployment of PEGR generally follows the following steps.

0. [Prerequisite](#Prerequisite)
   
   Install MariaDB, JDK and small packages

1. [Run WAR file with Tomcat](#Run-WAR-file-with-Tomcat) 

   Option1: standalone Tomcat

   Option2: Grails embedded Tomcat (easier alternative)

2. [Configure Apache](#Configure-Apache)

   a) proxy pass to Tomcat

   b) SSL configuration and enable https

3. [Configure Single Sign-On, e.g Shibboleth](#Configure-Single-Sign-on)


In contrast to the development environment, Groovy and Grails are not needed on the production server. We only need [Tomcat](http://tomcat.apache.org) to run the PEGR WAR file. 

The following instructions are based on CentOS 8, but deployment on other Linux systems should be very similar.


# Prerequisite: 

Install MariaDB, JDK and small packages. Note that although Groovy and Grails are used to develop PEGR, they are not required on production server. A tested stack of versions is listed below.

* MariaDB 10.4.6
* OpenJDK 1.8.0_212
* xlsx2csv 0.7.2 (download from the latest release's assets https://github.com/seqcode/pegr/releases)


### Install Maria DB

`$ sudo dnf install mariadb-server`

`$ sudo systemctl start mariadb`

`$ sudo systemctl status mariadb`

`$ sudo mysql_secure_installation`

### Import database and create user in Mariadb



`# CREATE DATABASE pegr;`

`# CREATE USER 'pegr'@'localhost' IDENTIFIED BY 'database_password';`

`# GRANT ALL PRIVILEGES ON pegr.* TO 'pegr'@'localhost';`

`# FLUSH PRIVILEGES;`

Get the startup database from https://github.com/seqcode/pegr/tree/master/sample_files
`$ mysql -u pegr -p pegr < pegr_timeStamp.sql`


### Install Java8

`$ sudo dnf install java-1.8.0-openjdk-devel`


### Install xlsx2csv

Download xlsx2csv from https://github.com/seqcode/pegr/releases and copy it to /usr/bin in your server


# Run WAR file with Tomcat

## Option1: standalone Tomcat

Install tomcat 8.5.57 

```
$ sudo useradd -r tomcat
$ sudo mkdir /usr/local/tomcat8
$ cd /usr/local/tomcat8
```

Download tomcat 8.5.57  install package from https://tomcat.apache.org/download-80.cgi#8.5.57  and put it to folder /usr/local/tomcat8

```
$ tar -xvf apache-tomcat-8.5.57.tar 
$ chown -R tomcat:tomcat /usr/local/tomcat8
$ echo "export CATALINA_HOME="/usr/local/tomcat8"" >> ~/.bashrc
$ source ~/.bashrc
```

Edit tomcat config file /usr/local/tomcat8/apache-tomcat-8.5.57/conf/server.xml:

Comment out HTTP connector
```
<!--
<Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
-->
```

Add AJP connector
```
<Connector secretRequired="false" port="8009" protocol="AJP/1.3" tomcatAuthentication="false" redirectPort="8443" address="127.0.0.1"  allowedRequestAttributesPattern=".*"/>
```

Move the pre-existing folders in /usr/local/tomcat8/apache-tomcat-8.5.57/webapps to a backup place.

Create file /etc/system/system/tomcat.service and add the following scripts

```
[Unit]
Description=Apache Tomcat Server
After=syslog.target network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
WorkingDirectory=/usr/local/tomcat8/apache-tomcat-8.5.57
Environment='CATALINA_PID=/usr/local/tomcat8/apache-tomcat-8.5.57/temp/tomcat.pid'
Environment='CATALINA_HOME=/usr/local/tomcat8/apache-tomcat-8.5.57'
Environment='CATALINA_BASE=/usr/local/tomcat8/apache-tomcat-8.5.57'
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'

ExecStart=/usr/local/tomcat8/apache-tomcat-8.5.57/bin/startup.sh
ExecStop=/usr/local/tomcat8/apache-tomcat-8.5.57/bin/shutdown.sh

RestartSec=10
Restart=always
[Install]
WantedBy=multi-user.target
```

And run

```
$ sudo systemctl daemon-reload
```



Create folder /usr/local/pegr and put pegr-config.properties (see [Configurations](https://github.com/seqcode/pegr/wiki/Configurations) for details) and .ssh files here.

Create folder /usr/local/pegr/files and put file QueueTemplate.xlsx here.

Remember to update the file pegr-config.properties.

Allow tomcat to access the folder
```
$ chown -R tomcat:tomcat /usr/local/pegr
```

Put pegr.war to /usr/local/tomcat8/apache-tomcat-8.5.57/webapps

```
$ sudo systemctl start tomcat
```

To enable tomcat service
```
$ sudo systemctl enable tomcat
```



## Option2: Grails embedded Tomcat (easier alternative)

Steps:
1. create folder /usr/local/pegr and put pegr.war, pegr-config.properties (see [Configurations](https://github.com/seqcode/pegr/wiki/Configurations) for details), .ssh, files here.

2. create /etc/systemd/system/pegr.service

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


start pegr 
```
    sudo systemctl daemon-reload # only needed for the first time
    sudo systemctl enable pegr   # only needed for the first time  
    sudo systemctl start pegr
```




# Configure Apache 

### a) Install apache and check it is working

`$ sudo dnf install httpd`

`$ sudo firewall-cmd --zone=public --permanent --add-port 80/tcp`

`$ sudo firewall-cmd --reload`

`$ sudo systemctl start httpd`

`$ sudo systemctl status httpd`


** open a browse and type (http://IP_address) to make sure default page of apache is showing up.


   b) proxy pass to Tomcat

   c) SSL configuration and enable https

### 1- Install mode_ssl and check if it working with apache

`dnf install mod_ssl`

`systemctl restart httpd`

`apachectl -M | grep ssl`
 
**It should show:** _ssl_module (shared)_

### 2- Open TCP port 443 to allow https connection

`firewall-cmd --zone=public --permanent --add-service=https`

`firewall-cmd --reload`

**Edit:** 

_SSLCertificateFile /etc/pki/tls/certs/myserver.cer_

_SSLCertificateKeyFile /etc/pki/tls/private/myserver.key_

   
   /etc/httpd/conf.d/ssl.conf

```
<VirtualHost _default_:443>
ProxyRequests Off
ProxyPreserveHost On
ProxyPass /pegr http://localhost:8081/pegr
ProxyPassReverse /pegr http://localhost:8081/pegr
</VirtualHost>
```
                
/etc/httpd/conf/httpd.conf

```
LoadModule proxy_module  {path-to-modules}/mod_proxy.so
RewriteEngine On
RewriteCond %{HTTPS} !=on
RewriteRule ^(.*) https://%{HTTP_HOST}$1 [R,L]
```


Update file /etc/httpd/conf/httpd.conf
```
RewriteEngine On
RewriteCond %{HTTPS} !=on
RewriteRule ^(.*) https://%{HTTP_HOST}$1 [R,L]
```

Update file /etc/httpd/conf.d/ssl.conf
```
<VirtualHost _default_:443>
…
ProxyRequests Off
ProxyPreserveHost On
ProxyPass /pegr ajp://localhost:8009/pegr

<Location /pegr>
  AuthType shibboleth
  Require shibboleth
</Location>
…
</VirtualHost>
```




# Configure Single Sign-On

## Example: Shibboleth

1. Update Shibboleth config

In file /etc/shibboleth/shibboleth2.xml, add `attributePrefix="AJP_"` to `ApplicationDefaults`.

2. Config Apache server

Update file /etc/httpd/conf.d/ssl.conf
```
<VirtualHost _default_:443>
…
<Location /pegr>
  AuthType shibboleth
  Require shibboleth
</Location>
…
</VirtualHost>
```


## Configure Cosign

/etc/httpd/conf/httpd.conf

`RequestHeader set REMOTE_USER %{REMOTE_USER}s`
                
/etc/httpd/cosign.d/cosign.conf

`CosignAllowPublicAccess Off`



