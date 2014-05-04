Hello World
===========

This is "Hello World" for Asterisk, the first setting and testing of SIP extension calling a service.

Edit /etc/asterisk/sip.conf
---------------------------

Go to the bottom of this file and add these lines:

```
[101]
type=friend
defaultuser=101
secret=112233
host=dynamic
qualify=yes
disallow=all
allow=gsm
allow=ulaw
```

Reload SIP configuration
------------------------

```
asterisk -rx "sip reload"
```

Configure user agent
--------------------

Configure your device, a softphone or IP phone, to use username **101** and password **112233**.

Please make sure that you saw the status Registered (or Ready) in your device.

Check registration status in server
-----------------------------------

```
asterisk -r
```

Above command will make you enter Asterisk console. Run this command inside Asterisk console.

```
sip show peers
```

Other way to do it is by running it using a single line of command from Linux console:

```
asterisk -rx "sip show peers"
```

Dial
----

From the registered SIP extension, please dial to **1000**.
