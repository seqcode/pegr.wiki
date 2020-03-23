Steps:
1. create folder /usr/local/pegr and put pegr.war, pegr-config.properties, .ssh, files here.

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

3. config Apache server
http://tomcat.apache.org/tomcat-7.0-doc/proxy-howto.html

/etc/httpd/conf/httpd.conf

```
LoadModule proxy_module  {path-to-modules}/mod_proxy.so
ProxyPass         /myapp  http://localhost:8081/myapp
ProxyPassReverse  /myapp  http://localhost:8081/myapp
RewriteEngine On
RewriteCond %{HTTPS} !=on
RewriteRule ^(.*) https://%{HTTP_HOST}$1 [R,L]
```
            
Restrict IP for connections to port 8081

SSL

/etc/httpd/conf.d/ssl.conf

```
<VirtualHost _default_:443>
ProxyRequests Off
ProxyPreserveHost On
ProxyPass /pegr http://localhost:8081/pegr
ProxyPassReverse /pegr http://localhost:8081/pegr
</VirtualHost>
```
                
Web Access

/etc/httpd/conf/httpd.conf

`RequestHeader set REMOTE_USER %{REMOTE_USER}s`
                
/etc/httpd/cosign.d/cosign.conf

`CosignAllowPublicAccess Off`

4. change default page: /var/www/thanos/html/index.html (sometimes, it's at /var/www/html/index.html)

```
<!DOCTYPE html>
<html>
      	<head>
              	<meta charset="utf-8" />
                <meta http-equiv="refresh" content="0; url=/pegr" />
        </head>
        <body>
              	<h1>Redirecting</h1>
                <p>If not redirected, please click on <a href="/pegr">here</a></p>
        </body>
</html>
```

5. start pegr 
```
    sudo systemctl daemon-reload # only needed for the first time
    sudo systemctl enable pegr.  # only needed for the first time  
    sudo systemctl start pegr
```

6. check the logs
    sudo journalctl -u pegr
