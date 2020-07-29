## Deploy minimal pegr on CentOS 8
* no SSL certificate
* no two-step authentication
* no communication with Next Generation Sequencer
* no communication with Galaxy

### 1- Install apache and check it is working

`$ sudo dnf install httpd`

`$ sudo firewall-cmd --zone=public --permanent --add-port 80/tcp`

`$ sudo firewall-cmd --reload`

`$ sudo systemctl start httpd`

`$ sudo systemctl status httpd`


** open a browse and type (http://IP_address) to make sure default page of apache is showing up.

### 2- Update apache configuration (set homepage for pegr and pass requests from httpd to pegr and from pegr to httpd)

`$ sudo vi /etc/httpd/conf/httpd.conf`

**Add to the bottom of httpd.conf file:** _ProxyPass /pegr http://localhost:8081/pegr_

**Add to the bottom of  httpd.conffile:** _ProxyPassReverse /pegr http://localhost:8081/pegr_

**Edit:** DocumentRoot _"/var/www/desired_hostname_abbreviation/html"_

**Edit below the commented line, #Further relax access to the default document root:** _<Directory "/var/www/desired_hostname_abbreviation/html">_

**Reload Apache:** `$ sudo systemctl reload httpd`

**Restart Apache:** `$ sudo systemctl restart httpd`

### 3-Install Mariadb 10.3

 `$ sudo dnf install mariadb-server`

 `$ sudo systemctl start mariadb`

 `$ sudo systemctl status mariadb`

 `$ sudo mysql_secure_installation`

### 4- Import database and create user in Mariadb

#### On the old server: 
`$ mysqldump -u username -p pegr > pegr_timeStamp.sql`

#### on the new server:

`$ mysql -u root -p`

`$ CREATE DATABASE pegr;`

`$ mysql -u root -p pegr < pegr_timeStamp.sql`

`$ CREATE USER 'pegr'@'localhost' IDENTIFIED BY 'database_password';`

`$ GRANT ALL PRIVILEGES ON * . * TO 'pegr'@'localhost';`

### 5- Install Java8 
`$ sudo dnf install java-1.8.0-openjdk-devel`

### 6- Copy xlsx2csv from old server to /usr/bin in the new server

`$ sudo cp xlsx2csv /usr/bin/`

### 7- Create a directory for pegr and for homepage of pegr

`$ sudo mkdir -p /usr/local/pegr/`

`$ sudo mkdir -p /var/www/hostname_abbreviation/html`

`$ sudo mkdir -p /usr/local/pegr/files`

`$ cp index.html var/www/desired_hostname_abbreviation/html`

`$ cp pegr-config.properties usr/local/pegr/`

`$ cp pegr.war /usr/local/pegr/`

### 8- Update the configuration file for pegr

`dataSource.password= database_password`

`grails.serverURL=http://hostname_IP_Address/pegr`

### 9- Run pegr
`sudo java -Dserver.port=8081 -Dhttp.proxyPort=80 -Dgrails.env=prod -jar /usr/local/pegr/pegr.war`



 