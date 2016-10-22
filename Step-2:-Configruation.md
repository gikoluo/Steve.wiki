I will create a common jar service to show that how to use steve step by step. I also list the configuration files for vary type of service.

# Step 1. Make a java service
You can get these sample codes from the git: [gikoluo/Steve](https://github.com/gikoluo/Steve/wiki)
##EchoServer.java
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
##MANIFEST.MF
```
Main-Class: EchoServer
Manifest-Version: 1.0
Created-By: 1.8.0_25 (Oracle Corporation)
```
## build.sh . Then make those code to a jar file name "echoserver.jar".
```bash
# rm -f echoserver.jar
# javac EchoServer.java
# jar cvfm echoserver.jar MANIFEST.MF *.class
```
## Start the service
```
➜  samples git:(master) ✗ java -jar echoserver.jar
starting echo server on port: 10888
```
NOTICE. This service won't quit until you interrupt it. It is important to be a service in supervisord.

So far, we have made a jar services, its port is **10888**, and the process can be identified by the name ***echoserver.jar***. 

# Step 2. Make this java program as a supervisord service
##echoserver.ini . This is the configuration for supervisor, put it into /etc/supervisor.d/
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
It is advised to try the start/stop commands in supervisorctl some times to make sure the process status is in your control.
```
# supervisorctl stop echoservice
# supervisorctl stop echoservice
# supervisorctl restart echoservice
```

# Step 3. Use steve to make the status more safety.
##echoserver.conf , This is the configuration for steve command, put this conf into steve/sa/config/echoserver.conf. 
```
[echoserver]
###set the port here. You have to check the port manually.
use_port=10888
###set the pname here. I will check the processname which contains this.
use_pname=echoserver.jar
###The supervisor service name here. steve will call supervisorctl commands such as ***supervisorctl start $supervisor_name*** 
supervisor_name=echoserver
###sleep N second for next checking
sleep_time=2
### How many times need to check
retry_time=5
### use kill in N times checking
forcekill=1
### use kill -9 in N times checking
forcekill9=3
```
It means these:
1. We have a service named "echoserver" in system;
2. The service use 10888 port, and with "echoservice.jar" in its process name.
3. We can find a supervisor service named "echoserver" too.
4. When check status failed, we will wait 2s for the next checking.
5. Steve will retry 5 times at the most.
6. In the second(forcekill=1) checking process, if the process is running steve will kill the process, with signal 15, and goto next checking
7. In the forth(forcekill9=3) checking process, if the process is running still, steve will kill the process forcely, with signal 9 and then go to next checking.

