Users need to prepare a file named "pegr-config.properties" and put it in the folder /usr/local/pegr. The file contains configurations for the PEGR application. Since there are some sensitive information, e.g. passwords, in the file, you need restrict access to the file. 

A sample "pegr-config.properties" file is provided [here](https://github.com/seqcode/pegr/blob/master/sample_files/pegr-config.properties). 

1. (required) Fields starting with "dataSource" are configurations to connect to the database. An example of connection to a MySQL or MariaDB database is as follows. Here "pegrDB" is the database name, and "my_username" and "my_password" are the database username and password respectively. You can substitute with your own values.

```
  dataSource.url=jdbc:mysql://localhost/pegrDB?useUnicode=true&characterEncoding=UTF-8
  dataSource.username=my_username
  dataSource.password=my_password
```


2. (required) The field "filesroot" points to the root directory for files that are used in PEGR, such as protocol PDF files, gel and sonication pictures, images of inventory items, and unknown index files. For example,
```
  filesroot=~/tmp
```

3. (required) Fields starting with 'sso' are Single Sign-On configurations. An example of 
```
  sso.type=
  sso.url=
  sso.principle=
```

If you do not need to use Single Sign-On for authentication, you can simply set them to "none". For example,
```
  sso.type=none
  sso.url=none
  sso.principle=none
```

4. (optional)
```
  grails.mail.host=
  grails.mail.port=
  grails.mail.username=
  grails.mail.password=
```


  grails.plugin.springsecurity.logout.afterLogoutUrl=
```

2. (optional) Fields starting with "ngsRepo" are the configurations to connect to the repository where the sequencing data is stored. PEGR needs
An example is 
```
  ngsRepo.host=
  ngsRepo.username=
  ngsRepo.port=
  ngsRepo.root=
  ngsRepo.keyfile=
```

```
  inventory.order.link=
```
