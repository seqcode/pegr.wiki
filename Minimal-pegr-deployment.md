Deploy minimal pegr on CentOS 8
* no two-step authentication 
* no SSL certificate
* no communication with Next Generation Sequencer
* no communication with Galaxy

1- Install apache and check it is working

$ sudo dnf install httpd
$ sudo firewall-cmd --zone=public --permanent --add-port 80/tcp
$ sudo firewall-cmd --reload
$ sudo systemctl start httpd
$ sudo systemctl status httpd


** open a browse and type (http://IP_address) to make sure default page of apache is showing up.
2- Update apache configuration
$ sudo vi /etc/httpd/conf/httpd.conf
      Add to the bottom of file: ProxyPass /pegr http://localhost:8081/pegr
      Add to the bottom of file: ProxyPassReverse /pegr http://localhost:8081/pegr
      Edit: DocumentRoot "/var/www/computer_name/html"
      Edit: # Further relax access to the default document root:
            <Directory "/var/www/computer_name/html">




2-Install Mariadb 
 $ sudo dnf install mariadb-server
 $ sudo systemctl start mariadb
 $ sudo systemctl status mariadb
 $ sudo mysql_secure_installation

3- Import database and create user in MariaDb

On the old server: 
$ mysqldump -u username -p pegr > pegr_timeStamp.sql

on the new server
$ mysql -u root -p
$ CREATE DATABASE pegr;
$ mysql -u root -p pegr < pegr_timeStamp.sql
$ CREATE USER 'pegr'@'localhost' IDENTIFIED BY 'your_password';
$ GRANT ALL PRIVILEGES ON * . * TO 'pegr'@'localhost';

4- Install Java8 
$ sudo dnf install java-1.8.0-openjdk-devel

5- Copy xlsx2csv from old server to usr/bin

6-




 