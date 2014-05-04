Asterisk 1.8 Installation in CentOS
===================================

Description
-----------

My machine name is ```ippbx01```, my normal user's username is ```anton```.  
My Linux distro is ```CentOS 6.3 minimal```.  

I use user ```root``` the whole time.

Please make sure that your CentOS is reachable from other workstations, and connected properly to the internet.

I put all source codes (*.gz files) in ```/root```, this is done by doing scp to the server using command scp, nautilus or winscp, or other methods. The point is to get the source packages uploaded to CentOS.

Update CentOS packages
----------------------

```
root@ippbx01~# yum update
```

Reboot your CentOS after yum finish updating.

Install development packages
----------------------------

Please make sure that you have installed these packages correctly

```
root@ippbx01~# yum install gcc gcc-c++ make kernel-devel ncurses-devel 
root@ippbx01~# yum install newt-devel mysql-devel openssl-devel libxml2-devel
root@ippbx01~# yum install zlib-devel wget perl
```

Make sure all the packages are in this directory (```/root```).

```
root@ippbx01~# cd /root                                        
root@ippbx01~# ls                                         
```

Install libpri first
--------------------

```
root@ippbx01:~# tar -zxvf  libpri-1.4.12.tar.gz           
root@ippbx01:~# cd libpri-1.4.12
root@ippbx01:~/libpri-1.4.12# make                         
root@ippbx01:~/libpri-1.4.12# make install                 
root@ippbx01:~/libpri-1.4.12# cd ../
```

A slight detour
---------------

This is due to CentOS 6.3 install different kernel name

Please make sure that the result of ```uname -r``` reflected the updated kernel version.  
This process is important to get ```DAHDI``` working properly.

```
root@ippbx01:~# uname -r
root@ippbx01:~# cd /usr/src/kernels
root@ippbx01:~# ln -s `uname -r` 2.6.32-279.el6.i686
root@ippbx01:~# cd
```

Continue to install DAHDI
-------------------------

```
root@ippbx01:~# tar -zxf  dahdi-linux-complete-2.6.1+2.6.1.tar.gz   
root@ippbx01:~# cd dahdi-linux-complete-2.6.1+2.6.1
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# make                
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# make install        
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# make config         
root@ippbx01:~/dahdi-linux-complete-2.6.1+2.6.1# cd ../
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
root@ippbx01:~/asterisk-1.8.15.1# cp contrib/init.d/rc.redhat.asterisk /etc/init.d/  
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

Enter Asterisk console:

```
root@ippbx01:~# asterisk -rvvv
```
