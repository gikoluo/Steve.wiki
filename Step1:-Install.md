#Install supervisor
1 Install

```
 yum install python-setuptools
 easy_install -U supervisor
```

2 Configuration supervisord
  Add these lines in the bottom of supervisor.conf. Separating the configuration for each services is always a good practice.
```
 echo_supervisord_conf > /etc/supervisord.conf
 mkdir /etc/supervisor.d
 vi /etc/supervisord.conf
```
supervisord.conf
```
[include]
files = /etc/supervisor.d/*.ini
```

3 Start supervisord
```
 supervisord
 supervisorctl status
```
> See http://supervisord.org/installing.html for more

4 Autostart supervisord  
 There are user-contributed scripts for various operating systems at: https://github.com/Supervisor/initscripts
 

#Install Steve
Get the code from github. No building needed
```
 git clone https://github.com/gikoluo/Steve
```


### Next 
 [Step 2: Configuration](./Step-2:-Setup-&-configurate)
