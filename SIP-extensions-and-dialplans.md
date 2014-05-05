SIP extensions and dialplans
============================

Edit /etc/asterisk/sip.conf
---------------------------

Add this line to the bottom of the file:

```
#include sip_friends.conf
```

Edit /etc/asterisk/extensions.conf
----------------------------------

Add this line to the bottom of the file:

```
#include extensions_main.conf
```

Explanations
------------

After successful installation, further more after successful 1st SIP setting and testing on day 1, we want to learn more about how to actually add extensions, in this case SIP extensions, and make them call each other, provide call services and create some sort of Class of Services.

SIP configurations, including SIP accounts are loaded from ```/etc/asterisk/sip.conf```.

Dialplans, call routes and services are configured and loaded from ```/etc/asterisk/extensions.conf```.

The idea of minimal edit to these files is to limit our hand to work with them. Instead, we will include other files from them and work from there.
