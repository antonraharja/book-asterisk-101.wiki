Asterisk 11 Installation in Ubuntu
==================================

Description
-----------

My machine name is ```ippbx01```, my normal user's username is ```anton```.  
My Linux distro is ```Ubuntu Desktop 14.04```.  

I become user ```root``` the whole time.

Please make sure that your Ubuntu is reachable from other workstations, and connected properly to the internet.

I put all source codes (*.gz files) in ```/home/anton```, this is done by doing scp to the server using command scp, nautilus or winscp, or other methods. The point is to get the source packages uploaded to Ubuntu.

Update Ubuntu packages
----------------------

```
anton@ippbx01$ sudo su -
root@ippbx01~# apt-get update
root@ippbx01~# apt-get upgrade
```

Reboot your Ubuntu after apt-get finish updating.

Install development packages
----------------------------

Please make sure that you have installed these packages correctly

```
root@ippbx01~# apt-get install build-essential zlib1g-dev libxml2-dev libncurses-dev libnewt-dev
root@ippbx01~# linux-headers-$(uname -r) libmysqlclient-dev  libssl-dev wget
```

Make sure all the packages are in this directory (```/home/anton```).

```
root@ippbx01~# cd /home/anton
root@ippbx01~# ls                                         
```

Install DAHDI first
--------------------

Before installing DAHDI please make sure that the result of ```uname -r``` reflected the updated kernel version and installed linux headers.

```
root@ippbx01:~# tar  -zxf  dahdi-linux-complete-2.6.1+2.6.1.tar.gz   
root@ippbx01:~# cd dahdi-linux-complete-2.6.1+2.6.1
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# make                
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# make install        
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# make config         
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# cd ../
```

Continue to install libpri
--------------------------

```
root@ippbx01:~# tar  -zxvf  libpri-1.4.12.tar.gz           
root@ippbx01:~# cd libpri-1.4.12
root@ippbx01:~/libpri-1.4.12# make                         
root@ippbx01:~/libpri-1.4.12# make install                 
root@ippbx01:~/libpri-1.4.12# cd ../
```

Finally install Asterisk
------------------------

```
root@ippbx01:~# tar -zxf  asterisk-1.8.15.1.tar.gz          
root@ippbx01:~# cd asterisk-1.8.15.1
```

Please note that if you upgrade or re-compile, do these 4 steps on every upgrade:

```
root@ippbx01:~/asterisk-1.8.15.1# ./configure                
root@ippbx01:~/asterisk-1.8.15.1# make menuconfig            
root@ippbx01:~/asterisk-1.8.15.1# make                       
root@ippbx01:~/asterisk-1.8.15.1# make install    
```

Do this once, if you upgrade or re-compile, do not repeat this step:

```
root@ippbx01:~/asterisk-1.8.15.1# make samples  
```

Setup init script so that asterisk will run on every reboot:

```
root@ippbx01:~/asterisk-1.8.15.1# cp contrib/init.d/rc.redhat.asterisk  /etc/init.d/  
root@ippbx01:~/asterisk-1.8.15.1# chkconfig --add rc.redhat.asterisk
root@ippbx01:~/asterisk-1.8.15.1# chkconfig rc.redhat.asterisk on
root@ippbx01:~/asterisk-1.8.15.1# vi /etc/init.d/rc.redhat.asterisk
```

Edit ```AST_SBIN``` in ```/etc/init.d/rc.redhat.asterisk``` to ```AST_SBIN=/usr/sbin```.

Disable selinux
---------------

Edit ```/etc/sysconfig/selinux``` and change ```SELINUX=enforcing``` to ```SELINUX=disabled```.

Disable iptables (for now)
--------------------------

```
root@ippbx01:~# chkconfig iptables off
```

Next time, you can enable it with options to unblock required ports only and block the rest.

Reboot and check if asterisk is running
---------------------------------------

Check if the process is exists:

```
root@ippbx01:~# ps ax | grep asterisk
```

Check if asterisk allocates network ports:

```
root@ippbx01:~# netstat -lnptu | grep asterisk
```
