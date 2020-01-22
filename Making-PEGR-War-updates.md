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

## Copying the *.War, generated in SomeDirectory/pegr/build/libs file over to a specific server

* We have two dedicated vmhosts to deploy PEGR for testing and deployment purposes.

Vmhost | URL | Purpose
--- | --- | ---
*juno* | _`juno.vmhost.psu.edu`_ | *Development*    :zap:
*thanos* | _`thanos.vmhost.psu.edu`_ | *Production* :fire:

* Take a snapshot of the server to which you will deploy your war file.
* Go to [https://self-service.vmhost.psu.edu/#/](https://self-service.vmhost.psu.edu/#/) and take a snapshot.

:exclamation:  Make sure you provide relevant name and description before making the snapshot.
* The snapshot name is better to be in the format of: Year_month_day_HourMinute_pegr.war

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
* stop `PEGR` server 
```shell
   sudo systemctl stop pegr
```

* Move the previous war file into **WAR_ARCHIVE**
```shell
   cd /usr/local/pegr/
   sudo mv pegr.war WAR_ARCHIVE/<YY_MM_DD_HourMinute>_pegr.war
```

* Copy the **latest war** file to pegr folder.
```shell
   sudo mv pegr.war /usr/local/pegr/
```
* Make sure `Tomcat` is not running (we use internal Tomcat) :cat:
```shell
  sudo systemctl stop tomcat
  sudo systemctl disable tomcat
```

* start `PEGR` server 
```shell
   sudo systemctl start pegr
```

:exclamation: Currently PEGR has been tested for:
Grails 3.3.10
Groovy 2.7.14
Java Zulu 8.36.0.1

. The PEGR server and *.war file is generated and tested on Mac OS and is deployed on CentOS 7.0


 