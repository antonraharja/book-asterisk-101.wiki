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
root@ippbx01~# apt-get install build-essential zlib1g-dev libxml2-dev libncurses-dev
root@ippbx01~# apt-get install libnewt-dev linux-headers-$(uname -r) libmysqlclient-dev
root@ippbx01~# apt-get install libssl-dev subversion wget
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
root@ippbx01:~# tar -zxf dahdi-linux-complete-current.tar.gz
root@ippbx01:~# cd dahdi-linux-complete-2.9.1.1+2.9.1/
root@ippbx01:~/dahdi-linux-complete-2.9.1.1+2.9.1# make all
root@ippbx01:~/dahdi-linux-complete-2.9.1.1+2.9.1# make install
root@ippbx01:~/dahdi-linux-complete-2.9.1.1+2.9.1# make config
root@ippbx01:~/dahdi-linux-complete-2.9.1.1+2.9.1# cd ../
```

Continue to install libpri
--------------------------

```
root@ippbx01:~# tar -zxf libpri-1.4-current.tar.gz
root@ippbx01:~# cd libpri-1.4.14/
root@ippbx01:~/libpri-1.4.14# make                         
root@ippbx01:~/libpri-1.4.14# make install                 
root@ippbx01:~/libpri-1.4.14# cd ../
```

Finally install Asterisk
------------------------

```
root@ippbx01:~# tar -zxf asterisk-11-current.tar.gz
root@ippbx01:~# cd asterisk-11.9.0/
```

Get the source of MP3. Of course if you don't plan to use MP3 files then you don't need to get it.

```
root@ippbx01:~/asterisk-11.9.0# ./contrib/scripts/get_mp3_source.sh
```

Please note that if you upgrade or re-compile always do these 4 steps on every upgrade:

```
root@ippbx01:~/asterisk-11.9.0# ./configure
root@ippbx01:~/asterisk-11.9.0# make menuconfig
root@ippbx01:~/asterisk-11.9.0# make
root@ippbx01:~/asterisk-11.9.0# make install
```

Do below command once only on first installation. If you upgrade or re-compile then do not repeat this step:

```
root@ippbx01:~/asterisk-11.9.0# make samples  
```

Continue installation, next to edit ```/etc/asterisk/asterisk.conf```.

Look for option ```live_dangerously```, the default value on Asterisk 11 is ```no``` but commented so its a ```yes``` actually. On Asterisk 12 this option will be defaulted to ```no``` therefore I suggest to follow that.

Change ```;live_dangerously = no``` to ```live_dangerously = no``` (notice that semi-colon character or the comment mark is removed).

Last, setup init script so that asterisk will run on every reboot:

```
root@ippbx01:~/asterisk-11.9.0# cp contrib/init.d/rc.debian.asterisk /etc/init.d/  
root@ippbx01:~/asterisk-11.9.0# update-rc.d rc.debian.asterisk defaults
```

Edit /etc/init.d/rc.debian.asterisk
-----------------------------------

```
root@ippbx01:~/asterisk-11.9.0# vi /etc/init.d/rc.debian.asterisk
```

Locate these configuration and change them:

```
DAEMON=__ASTERISK_SBIN_DIR__/asterisk
ASTVARRUNDIR=__ASTERISK_VARRUN_DIR__
ASTETCDIR=__ASTERISK_ETC_DIR__
```

Change into:

```
DAEMON=/usr/sbin/asterisk
ASTVARRUNDIR=/var/run/asterisk
ASTETCDIR=/etc/asterisk
```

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
