Users need to prepare a file named "pegr-config.properties" and put it in the folder /usr/local/pegr. The file contains configurations for the PEGR application. Since there are some sensitive information, e.g. passwords, in the file, you need restrict access to the file. 

A sample "pegr-config.properties" file is provided [here](https://github.com/seqcode/pegr/blob/master/sample_files/pegr-config.properties). 

```
  dataSource.url=
  dataSource.username=
  dataSource.password=
  ngsRepo.host=
  ngsRepo.username=
  ngsRepo.port=
  ngsRepo.root=
  ngsRepo.keyfile=
  filesroot=
  grails.mail.host=
  grails.mail.port=
  grails.mail.username=
  grails.mail.password=
  sso.url=
  sso.type=
  sso.principle=
  grails.plugin.springsecurity.logout.afterLogoutUrl=
  inventory.order.link=
  tomcat.version=
```

The "dataSource" related fields are for the database connection. The "Walle" related fields are used to connect to the repository of sequencer generated files. The "filesroot" is the root folder for saving the PEGR files, e.g. gel images. The "grails.mail" related field are the connection credentials for mails. And "cosign" points to the Cosign Single SignOn url and "grails.plugin.springsecurity.logout.afterLogoutUrl" is the logout url for Cosign Single SignOn.
