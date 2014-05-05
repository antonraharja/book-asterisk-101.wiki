SIP extensions and dialplans
============================


Introduction
------------

After successful installation, further more after successful the first SIP setting and testing on [[Chapter 1]],
we want to learn more about how to actually add extensions, in this case SIP extensions, and make them call
each other, provide call services and create some sort of Class of Services.

* SIP configurations, including SIP accounts are loaded from ```/etc/asterisk/sip.conf```.
* Dialplans, call routes and services are configured and loaded from ```/etc/asterisk/extensions.conf```.

Instead of working directly with above files, we will instead use other files which has been included from above files.

* SIP extensions will be added in ```/etc/asterisk/sip_friends.conf```.
* Dialplans will be added in ```/etc/asterisk/extensions_main.conf```.

Edit /etc/asterisk/sip.conf
---------------------------

From this file we will include ```sip_friends.conf```.

Add this line to the bottom of the file:

```
#include sip_friends.conf
```

Edit ```/etc/asterisk/sip_friends.conf```
-----------------------------------------

```
; vi /etc/asterisk/sip_friends.conf
; this file included by /etc/asterisk/sip.conf
; SIP accounts that will be used as extension will be configured here


[101]
type=friend
host=dynamic
context=office
defaultuser=101
secret=112233
qualify=yes
nat=yes
canreinvite=no
disallow=all
allow=gsm
allow=ulaw
callerid="Phone 1" <5101>
deny=0.0.0.0/0.0.0.0
permit=192.168.0.0/255.255.255.0


[102]
type=friend
host=dynamic
context=office
defaultuser=102
secret=112233
qualify=yes
nat=yes
canreinvite=no
disallow=all
allow=gsm
allow=ulaw
callerid="Phone 2" <5102>
deny=0.0.0.0/0.0.0.0
permit=192.168.0.0/255.255.255.0
```

Edit /etc/asterisk/extensions.conf
----------------------------------

From this file we will include ```extensions_main.conf```.

Add this line to the bottom of the file:

```
#include extensions_main.conf
```

Edit ```/etc/asterisk/extensions_main.conf```
---------------------------------------------

```
; vi /etc/asterisk/extensions_main.conf
; this file included by /etc/asterisk/extensions.conf

#include extensions_phones.conf
#include extensions_services.conf
#include extensions_cos.conf

; Please make sure that above files are exists in /etc/asterisk
; If they don't exists then you need to create them
```
