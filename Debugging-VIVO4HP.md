So far the only issue I've run into is if the site sits idle for awhile, and you have to restart Tomcat, you'll see a Journal-related Java error in the startup error page. To resolve:

    $ service tomcat7 stop
    $ cd /usr/local/vdata/tdbModels/
    $ mv journal.jrnl journal.jrnl-old2
    $ service tomcat7 start
    $ tail -f /var/log/tomcat7/catalina.out
