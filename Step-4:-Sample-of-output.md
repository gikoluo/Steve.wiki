```
# ./steve.sh -s myserver -k restart
type=tomcat
supervisor_name=tomcat
use_port=8000
use_pname=tomcat
sleep_time=20
retry_time=5
forcekill=1
forcekill9=3
INFO.    === Step1 Stoping...===
type=tomcat
supervisor_name=tomcat
use_port=8000
use_pname=tomcat
sleep_time=20
retry_time=5
forcekill=1
forcekill9=3
DEBUG.   Checking port 8000...
DEBUG.   Port 8000 #{28162} is used
SUCCESS. Checked: Port 8000 #{28162} is running.
DEBUG.   Checking pname...
DEBUG.   Process named tomcat #{22507
22532
28162} exists
INFO.    Checked process: tomcat is running.
DEBUG.   Checking supervisor...
DEBUG.   ===Stoping...===
CMD.      supervisorctl stop tomcat
INFO.    Supervisorctl return: tomcat: stopped
DEBUG.   Checking after stop...
DEBUG.   Sleeping... 20, Loop 0
DEBUG.   Port 8000 #{28162} is used
WARNING. Check port 8000 #28162 is still running.
DEBUG.   Process named tomcat #{22532
28162} exists
WARNING. Check process name tomcat 22532
28162 is still running.
DEBUG.   Sleeping... 20, Loop 1
DEBUG.   Port 8000 #{28162} is used
WARNING. Check port 8000 #28162 is still running.
WARNING. Use Kill TERM to stop the process #{28162} on port 8000
DEBUG.   Process named tomcat #{22532
28162} exists
WARNING. Check process name tomcat 22532
28162 is still running.
WARNING. Use Kill TERM to stop the process 22532
28162 named tomcat
DEBUG.   Sleeping... 20, Loop 2
DEBUG.   Port 8000 is free
SUCCESS. Check port 8000 success.
DEBUG.   Process named tomcat does NOT exists
SUCCESS. Check process name tomcat success.
SUCCESS. === The 'myserver' has been stopped. ===
INFO.
INFO.
INFO.    === Step2 Then Starting...===
type=tomcat
supervisor_name=tomcat
use_port=8000
use_pname=tomcat
sleep_time=20
retry_time=5
forcekill=1
forcekill9=3
DEBUG.   Port 8000 is free
DEBUG.   Process named tomcat does NOT exists
CMD.      supervisorctl status tomcat
INFO.    The previously status is STOPPED
DEBUG.   ===Starting...===
CMD.      supervisorctl start tomcat
INFO.    Supervisorctl return: tomcat: started
DEBUG.   Checking after started...
DEBUG.   Sleeping... 20, Loop 0
DEBUG.   OK. Supervisor process tomcat started
DEBUG.   Port 8000 #{22767} is used
SUCCESS. Port 8000 started
DEBUG.   Process named tomcat #{22757
22767} exists
SUCCESS. process name tomcat #22757
22767 is running
SUCCESS. ===== OK. service 'myserver' started. =====
```

```
# ./steve.sh -s myserverapi -k restart
type=jar
supervisor_name=myserverapi
use_port=8080
use_pname=myserverapi-server-1.0.1-SNAPSHOT.jar
sleep_time=20
retry_time=5
forcekill=1
forcekill9=3
INFO.    === Step1 Stoping...===
type=jar
supervisor_name=myserverapi
use_port=8080
use_pname=myserverapi-server-1.0.1-SNAPSHOT.jar
sleep_time=20
retry_time=5
forcekill=1
forcekill9=3
DEBUG.   Checking port 8080...
DEBUG.   Port 8080 #{22508} is used
SUCCESS. Checked: Port 8080 #{22508} is running.
DEBUG.   Checking pname...
DEBUG.   Process named myserverapi-1.0.1-SNAPSHOT.jar #{22508} exists
INFO.    Checked process: myserverapi-1.0.1-SNAPSHOT.jar is running.
DEBUG.   Checking supervisor...
DEBUG.   ===Stoping...===
CMD.      supervisorctl stop myserverapi
INFO.    Supervisorctl return: myserverapi: stopped
DEBUG.   Checking after stop...
DEBUG.   Sleeping... 20, Loop 0
DEBUG.   Port 8080 is free
SUCCESS. Check port 8080 success.
DEBUG.   Process named myserverapi-1.0.1-SNAPSHOT.jar does NOT exists
SUCCESS. Check process name myserverapi-1.0.1-SNAPSHOT.jar success.
SUCCESS. === The 'myserverapi' has been stopped. ===
INFO.
INFO.
INFO.    === Step2 Then Starting...===
type=jar
supervisor_name=myserverapi
use_port=8080
use_pname=myserverapi-1.0.1-SNAPSHOT.jar
sleep_time=20
retry_time=5
forcekill=1
forcekill9=3
DEBUG.   Port 8080 is free
DEBUG.   Process named myserverapi-1.0.1-SNAPSHOT.jar does NOT exists
CMD.      supervisorctl status myserverapi
INFO.    The previously status is STOPPED
DEBUG.   ===Starting...===
CMD.      supervisorctl start myserverapi
INFO.    Supervisorctl return: myserverapi: started
DEBUG.   Checking after started...
DEBUG.   Sleeping... 20, Loop 0
DEBUG.   OK. Supervisor process myserverapi started
DEBUG.   Port 8080 is free
WARNING. check port 8080 failed.
DEBUG.   Process named myserverapi-1.0.1-SNAPSHOT.jar #{22923} exists
SUCCESS. process name myserverapi-1.0.1-SNAPSHOT.jar #22923 is running
DEBUG.   Sleeping... 20, Loop 1
DEBUG.   OK. Supervisor process myserverapi started
DEBUG.   Port 8080 is free
WARNING. check port 8080 failed.
DEBUG.   Process named myserverapi-1.0.1-SNAPSHOT.jar #{22923} exists
SUCCESS. process name myserverapi-1.0.1-SNAPSHOT.jar #22923 is running
DEBUG.   Sleeping... 20, Loop 2
DEBUG.   OK. Supervisor process myserverapi started
DEBUG.   Port 8080 #{22923} is used
SUCCESS. Port 8080 started
DEBUG.   Process named myserverapir-1.0.1-SNAPSHOT.jar #{22923} exists
SUCCESS. process name myserverapi-1.0.1-SNAPSHOT.jar #22923 is running
SUCCESS. ===== OK. service 'myserverapi' started. =====
```