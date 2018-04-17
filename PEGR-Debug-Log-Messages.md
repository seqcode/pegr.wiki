### How to Mute the Debug/Log Messages in PEGR Config File:

All the log configurations are in the Config.groovy file in `~/pegr/grails-app/conf/Config.groovy`

![Config.groovy](https://psu.box.com/shared/static/wm48ix5yiou70923glq4rn7hohi0leip.png)

* If you comment the “console name: …..” Line, the log messages in your terminal will be muted.
* If you comment the “rollingFile name: …..” Line, the log messages won’t be written to the stacktrace.log file.

So, comment whatever appenders you don’t want to have while running the application OR you can just comment the line: `debug ‘stacktrace’` in the screenshot, so you don’t see the stacktrace output in your terminal.

Don’t forget to comment what is inside the root section if you comment anyone of the appenders.
