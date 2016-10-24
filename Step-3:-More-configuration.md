
# Jar
jarapi.ini - supervisor configuration
```
[program:jarapi]
command=/opt/jdk1.8.0_91/bin/java -jar /data/www/api/jarapi-1.0.1-SNAPSHOT.jar
process_name=%(program_name)s
directory=/data/www/api/
autostart=true
autorestart=true
stderr_logfile=/tmp/logs/%(program_name)s.error.log
stdout_logfile=/tmp/logs/%(program_name)s.log
```

jarapi.conf - steve configuration
```
#[jarapi]
type=jar
supervisor_name=jarapi
###set the port here. You have to check the port manually.
use_port=8080
use_pname=jarapi-1.0.1-SNAPSHOT.jar
sleep_time=20
```

# Tomcat
supervisord_wrapper.sh  
The supervisor need a daemon service, so web need to wrapper the tomcat service will the codes below:
```
#!/bin/bash
# Source: https://confluence.atlassian.com/plugins/viewsource/viewpagesrc.action?pageId=252348917
export TOMCAT_HOME=/data/tomcat
export CATALINA_HOME=/data/tomcat
#cd $TOMCAT_HOME/bin
function shutdown()
{
    date
    echo "Shutting down Tomcat"
    unset CATALINA_PID # Necessary in some cases
    unset LD_LIBRARY_PATH # Necessary in some cases
    unset JAVA_OPTS # Necessary in some cases

    $TOMCAT_HOME/bin/catalina.sh stop 10
}

date
echo "Starting Tomcat"
export CATALINA_PID=/tmp/$$
export JAVA_HOME=/opt/jdk1.7.0_80

#export LD_LIBRARY_PATH=/usr/local/apr/lib
#export JAVA_OPTS="-Dcom.sun.management.jmxremote.port=8999 -Dcom.sun.management.jmxremote.password.file=/etc/tomcat.jmx.pwd -Dcom.sun.management.jmxremote.access.file=/etc/tomcat.jmxremote.access -Dcom.sun.management.jmxremote.ssl=false -Xms128m -Xmx3072m -XX:MaxPermSize=256m"

# Uncomment to increase Tomcat's maximum heap allocation
# export JAVA_OPTS=-Xmx512M $JAVA_OPTS

#clean the cache
rm -rf $TOMCAT_HOME/work/Catalina/
. $TOMCAT_HOME/bin/catalina.sh start

# Allow any signal which would kill a process to stop Tomcat
trap shutdown HUP INT QUIT ABRT KILL ALRM TERM TSTP

echo "Waiting for `cat $CATALINA_PID`"
wait `cat $CATALINA_PID`
```

tomcat.ini - configuration for supervisor, call the wrapper of tomcat
```
[program:tomcat]
directory=/data/tomcat
command=/root/shell/supervisord_wrapper.sh
```

tomcat.conf - configuation for steve
```
#[tomcat]
type=tomcat
supervisor_name=tomcat
###set the port here. You have to check the port manually.
use_port=8000
use_pname=tomcat
sleep_time=20
### How many times need to check
retry_time=5
### use kill in N times checking
forcekill=1
### use kill -9 in N times checking
forcekill9=3
```

# Weblogic
This configuration will restart the whole weblogic service, not for one program in it.

weblogic.ini - configuration for supervisor, with an SERVERNAME named "HelloWeblogic" set in environment.
```
[program:weblogic]
directory=/home/weblogic/
command=/home/weblogic/bin/startWebLogic.sh
environment=SERVER_NAME="MyTestServer"
```
weblogic.conf - configuation for steve
```
[weblogic]
type=weblogic
supervisor_name=weblogic
###set the port here. You have to check the port manually.
use_port=8001
use_pname=MyTestServer
sleep_time=20
### How many times need to check
retry_time=5
### use kill in N times checking
forcekill=1
### use kill -9 in N times checking
forcekill9=3
```
***"MyTestServer" in environment and use_pname should match with the server name set in weblogic config.xml file.***


### Next
 [Step 4: Samples of output](./Step-4:-Samples-of-output)
