steps to use SSL in pegr deployment on CentOS8

### 1- Install mode_ssl and check if it working with apache

`dnf install mod_ssl`

`systemctl restart httpd`

`apachectl -M | grep ssl`
 
**It should show:** _ssl_module (shared)_

### 2- Open TCP port 443 to allow https connection

`firewall-cmd --zone=public --permanent --add-service=https`

`firewall-cmd --reload`

### 3- Get a self-signed SSL certificate and a key

`openssl req -nodes -newkey rsa:2048 -keyout  /etc/pki/tls/private/myserver.key -out /etc/pki/tls/certs/server.csr`

### 4- send server.csr file, generated in step 3, to an agent to get a certificate file (server.cer) and copy that to /etc/pki/tls/certs/

### 5- Update SSL configuration file (/etc/httpd/conf.d/ssl.conf) to provide SSL key and certificate addresses:

**Edit:** 

_SSLCertificateFile /etc/pki/tls/certs/myserver.cer_

_SSLCertificateKeyFile /etc/pki/tls/private/myserver.key_

### 6- Update SSL configuration file for server name, alias name and proxy requests

**Edit:**

_DocumentRoot "/var/www/nova/html"_

_ServerName server_name_with_certificate:443_

_ServerAlias alias_name_

_ProxyRequests Off_

_ProxyPreserveHost On_


### 6- Update Apache configuration file (/etc/httpd/conf/httpd.conf) to redirect http requests to https

**Add to the end of the file:**

_RewriteEngine On_

_RewriteCond %{HTTPS} !=on_

_RewriteRule ^(.*) https://%{HTTP_HOST}$1 [R,L]_

### 8-Restart apache

sudo systemctl restart httpd