Configuration files within PEGR are located in the folder pegr/grails-app/conf. Most of the configuration are stored in the files application.groovy and application.yml. In fact, the two files are equivalent and the only difference is the format. There is no specific reason that one configuration in one file cannot be in the other file. The following section explains some of the configurations.

1. dataSource. This defines the database connections. Each environment (development, test or production) can have its own settings. For security, the username and passwords are actually saved in a separate file pointed by "grails.config.locations" (see below).

2. authorization. The field "grails.plugin.springsecurity.providerNames" defines all the authorization mechanisms used in PEGR (see https://github.com/seqcode/pegr/wiki/Authentication-and-authorization for details). The fields "grails.plugin.springsecurity.securityConfigType" and "grails.plugin.springsecurity.interceptUrlMap" define the url based authorization.

4. maxFileSize. The maximum file size that can be uploaded to PEGR. Files need to be uploaded to PEGR include sample submission files and image files.

5. grails.config.locations. Some of the configurations contain sensitive information like passwords. In this case, you might want to hide the information somewhere else. One way is to create a secret file with restricted access for the sensitive information and store it somewhere else. Then append the file path to "grails.config.locations". The fields usually defined in the secret file are listed below. The "dataSource" related fields are for the database connection. The "Walle" related fields are used to connect to the repository of sequencer generated files. The "filesroot" is the root folder for saving the PEGR files, e.g. gel images. The "grails.mail" related field are the connection credentials for mails. And "cosign" points to the Cosign Single SignOn url and "grails.plugin.springsecurity.logout.afterLogoutUrl" is the logout url for Cosign Single SignOn.

```
dataSource.url=
dataSource.username=
dataSource.password=
walle.host=
walle.username=
walle.port=
walle.root=
walle.keyfile=
filesroot=
grails.mail.host=
grails.mail.port=
grails.mail.username=
grails.mail.password=
cosign=
grails.plugin.springsecurity.logout.afterLogoutUrl=
```

6. debug/log Messages:

All the log configurations are in the Config.groovy file in `~/pegr/grails-app/conf/Config.groovy`

![Config.groovy](https://psu.box.com/shared/static/wm48ix5yiou70923glq4rn7hohi0leip.png)

* If you comment the “console name: …..” Line, the log messages in your terminal will be muted.
* If you comment the “rollingFile name: …..” Line, the log messages won’t be written to the stacktrace.log file.

So, comment whatever appenders you don’t want to have while running the application OR you can just comment the line: `debug ‘stacktrace’` in the screenshot, so you don’t see the stacktrace output in your terminal.

Don’t forget to comment what is inside the root section if you comment anyone of the appenders.
