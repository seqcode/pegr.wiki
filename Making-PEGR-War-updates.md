## Creating the war file

* Go to the **pegr** working directory on your local machine.

* Remove any previous builds in your working directory.
```
   grails clean
```
* Generate a new war file. 
```
   grails war
```

## Copying the War file over to a specific server

* We have two dedicated vmhosts to deploy PEGR for testing and deployment purposes.

Vmhost | URL | Purpose
--- | --- | ---
*Shaunline* | _`shaunline.vmhost.psu.edu`_ | *Development*    :zap:
*Francline* | _`francline.vmhost.psu.edu`_ | *Production* :fire:

* Take a snapshot of the server to which you will deploy your war file.
* Go to [https://self-service.vmhost.psu.edu/#/](https://self-service.vmhost.psu.edu/#/) and take a snapshot.

:exclamation: `make sure you provide relevant name and description before making the snapshot.`

* Copy the _**war** file_ from your local machine to the vmhost using the `scp` command.
```bash
   scp -P 1855 target/pegr-0.1.war <vmhost URL>:pegr.war
```
:exclamation: `The war file you copied is available on the server (vmhost) at` :sparkles: `/home/<your_username>/pegr.war` :sparkles:

## Deploying the War file
* `SSH` into the vmhost.
```shell
   ssh <your_username>@<vmhost_URL> -p 1855
```
* Stop the `Tomcat` server :cat:
```shell
   sudo service tomcat stop
```
* Move the previous war file into **WAR_ARCHIVE**
```shell
   cd /usr/share/tomcat/webapps/
   sudo mv pegr.war WAR_ARCHIVE/<YY_MM_DD>_pegr.war
```
* Remove the **pegr** folder
```shell
   sudo rm -r pegr/
```
* Copy the **latest war** file to tomcat folder.
```shell
   sudo mv ~/pegr.war .
```
* Restart `Tomcat` server :cat:
```shell
   sudo service tomcat start
```




 