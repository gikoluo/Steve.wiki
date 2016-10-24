I will create a common jar service to show that how to use steve step by step. I also list the configuration files for vary type of service.

## 1. Make a java service
You can get these sample codes from the git: [gikoluo/Steve](https://github.com/gikoluo/Steve/wiki)
### EchoServer.java
```java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.ServerSocket;
import java.net.Socket;

public class EchoServer {

    public EchoServer(int port) throws IOException {

        ServerSocket serverSocket = new ServerSocket(port);
        System.out.println("starting echo server on port: " + port);
        while (true) {
            Socket socket = serverSocket.accept();
            System.err.println("accept connection from client");
            InputStream in = socket.getInputStream();
            OutputStream out = socket.getOutputStream();
            byte[] b = new byte[4 * 1024];
            int len;
            while ((len = in.read(b)) != -1) {
                out.write(b, 0, len);
            }
            System.err.println("closing connection with client");
            out.close();
            in.close();
            socket.close();
        }
    }

    public static void main(String[] args) throws IOException {
        new EchoServer(10888);
    }
}
```
### MANIFEST.MF
```
Main-Class: EchoServer
Manifest-Version: 1.0
Created-By: 1.8.0_25 (Oracle Corporation)
```
### build.sh
Then make codes to a executable jar file named "echoserver.jar".
```bash
# rm -f echoserver.jar
# javac EchoServer.java
# jar cvfm echoserver.jar MANIFEST.MF *.class
```
### Start the service
```
➜  samples git:(master) ✗ java -jar echoserver.jar
starting echo server on port: 10888
```
NOTICE. This service won't quit until you interrupt it. It is important to be a service in supervisord.

So far, we have made a jar services, its port is **10888**, and the process can be identified by the name ***echoserver.jar***. 

## 2. Make the java program as a supervisord service
### echoserver.ini
This is the configuration for supervisor, put it into /etc/supervisor.d/
```
[program:echoserver]
command=/usr/local/bin/java -jar /data/giko/steve/sample/hello.jar
process_name=%(program_name)s
directory=/data/giko/steve/sample/
autostart=true
autorestart=true
stderr_logfile=/data/giko/steve/sample/logs/%(program_name)s.err.log
stdout_logfile=/data/giko/steve/sample/logs/%(program_name)s.out.log
```
And then restart supervisord. Keep the program service is stopped before restart supervisord.
```
# killall supervisord
# supervisord
# supervisorctl status
echoserver                      RUNNING   pid 3191, uptime 0:00:21
```
It is advised to try the supervisorctl commands several times to make sure the process is in your control.
```
# supervisorctl start echoservice
# supervisorctl stop echoservice
# supervisorctl restart echoservice
# ps aux | grep echoservice  # for status checking
```

## 3. Setup steve to make the start or stop actions more safety.

### echoserver.conf  
This is the steve command configuration for echoserver, put this file into steve/sa/config/echoserver.conf. 
```
[echoserver]
###set the port here. You have to check the port manually.
use_port=10888
###set the pname here. I will check the processname which contains this.
use_pname=echoserver.jar
###The supervisor service name here. steve will call supervisorctl commands such as ***supervisorctl start $supervisor_name*** 
supervisor_name=echoserver
###sleep N second for next checking
sleep_time=20
### How many times need to check
retry_time=5
### use kill in N times checking
forcekill=1
### use kill -9 in N times checking
forcekill9=3
```
It means:

1. We have a service named "echoserver" in system;
2. The service use 10888 port, and with "echoservice.jar" in its process name.
3. We can find a supervisor service named "echoserver" too.
4. When check status failed, we will wait 20s for the next checking.
5. Steve will retry 5 times at the most.
6. In the second(forcekill=1) checking process, if the process is running steve will kill the process, with signal 15, and goto next checking
7. In the forth(forcekill9=3) checking process, if the process is running still, steve will kill the process forcely, with signal 9 and then go to next checking.

## 4. Steve command example and outputs  
stop command
```
# ./steve.sh -s echoserver -k stop
DEBUG.   Checking port 10888...
DEBUG.   Port 10888 #{27030} is used
SUCCESS. Checked: Port 10888 #{27030} is running.
DEBUG.   Checking pname...
DEBUG.   Process named echoserver.jar #{27030} exists
INFO.    Checked process: echoserver.jar is running.
DEBUG.   Checking supervisor...
DEBUG.   ===Stoping...===
CMD.      supervisorctl stop echoserver
INFO.    Supervisorctl return: echoserver: stopped
DEBUG.   Checking after stop...
DEBUG.   Sleeping... 20, Loop 0
DEBUG.   Port 10888 is free
SUCCESS. Check port 10888 success.
DEBUG.   Process named echoserver.jar does NOT exists
SUCCESS. Check process name echoserver.jar success.
SUCCESS. === The 'echoserver' has been stopped. ===
```
start command
```
#./steve.sh -s echoserver -k start
DEBUG.   Port 10888 is free
DEBUG.   Process named echoserver.jar does NOT exists
CMD.      supervisorctl status echoserver
INFO.    The previously status is STOPPED
DEBUG.   ===Starting...===
CMD.      supervisorctl start echoserver
INFO.    Supervisorctl return: echoserver: started
DEBUG.   Checking after started...
DEBUG.   Sleeping... 20, Loop 0
DEBUG.   OK. Supervisor process echoserver started
DEBUG.   Port 10888 is free
WARNING. check port 10888 failed.
DEBUG.   Process named echoserver.jar #{27184} exists
SUCCESS. process name echoserver.jar #27184 is running
DEBUG.   Sleeping... 20, Loop 1
DEBUG.   OK. Supervisor process echoserver started
DEBUG.   Port 8080 #{27184} is used
SUCCESS. Port 8080 started
DEBUG.   Process named echoserver.jar #{27184} exists
SUCCESS. process name echoserver.jar #27184 is running
SUCCESS. ===== OK. service 'echoserver' started. =====
```

restart command with killing
```
# ./steve.sh -s tomcat -k restart
INFO.    === Step1 Stoping...===
DEBUG.   Checking port 8000...
DEBUG.   Port 8000 #{1397} is used
SUCCESS. Checked: Port 8000 #{1397} is running.
DEBUG.   Checking pname...
DEBUG.   Process named tomcat #{1397} exists
INFO.    Checked process: tomcat is running.
DEBUG.   Checking supervisor...
DEBUG.   ===Stoping...===
CMD.      supervisorctl stop tomcat
INFO.    Supervisorctl return: tomcat: stopped
DEBUG.   Checking after stop...
DEBUG.   Sleeping... 20, Loop 0
DEBUG.   Port 8000 is free
SUCCESS. Check port 8000 success.
DEBUG.   Process named tomcat #{1397} exists
WARNING. Check process name tomcat 1397 is still running.
DEBUG.   Sleeping... 20, Loop 1
DEBUG.   Port 8000 is free
SUCCESS. Check port 8000 success.
DEBUG.   Process named tomcat #{1397} exists
WARNING. Check process name tomcat 1397 is still running.
WARNING. Use Kill TERM to stop the process 1397 named tomcat
DEBUG.   Sleeping... 20, Loop 2
DEBUG.   Port 8000 is free
SUCCESS. Check port 8000 success.
DEBUG.   Process named tomcat does NOT exists
SUCCESS. Check process name tomcat success.
SUCCESS. === The 'tomcat' has been stopped. ===
INFO.
INFO.
INFO.    === Step2 Then Starting...===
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
DEBUG.   Port 8000 #{27458} is used
SUCCESS. Port 8000 started
DEBUG.   Process named tomcat #{27458} exists
SUCCESS. process name tomcat #27458 is running
SUCCESS. ===== OK. service 'tomcat' started. =====
```
### Next
[Step 3: More configuration](./Step-3:-More-configuration#jar)