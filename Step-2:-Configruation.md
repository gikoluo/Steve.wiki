I will create a common jar service to show that how to use steve step by step. I also list the configuration files for vary type of service.

# Java code  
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
rm -f echoserver.jar
javac EchoServer.java
jar cvfm echoserver.jar MANIFEST.MF *.class
```
## Start it
```
➜  samples git:(master) ✗ java -jar echoserver.jar
starting echo server on port: 10888
```

So far, we have made a jar services, its port is **10888**, and the process can be identified by the name ***echoserver.jar***. 

# Make java as a supervisor services  
##echoserver.ini , put this ini into /etc/supervisor.d/
```
[program:echoserver]
command=/Library/Java/JavaVirtualMachines/jdk1.8.0_25.jdk/Contents/Home/bin/java -jar /data/giko/steve/sample/hello.jar
process_name=%(program_name)s
directory=/data/giko/steve/sample/
autostart=true
autorestart=true
stderr_logfile=/data/giko/steve/sample/logs/%(program_name)s.err.log
stdout_logfile=/data/giko/steve/sample/logs/%(program_name)s.out.log
```
##echoserver.conf , put this conf into sa/config/echoserver.conf
```
[echoserver]
###set the port here. You have to check the port manually.
use_port=10888
###set the pname here. I will check the processname which contains this.
use_pname=echoserver.jar
###sleep N second for next checking
sleep_time=2
### How many times need to check
retry_time=5
### use kill in N times checking
forcekill=1
### use kill -9 in N times checking
forcekill9=3
```