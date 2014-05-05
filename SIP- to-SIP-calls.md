# SIP to SIP calls

We are advancing the [[Hello World]]. We will make 2 SIP phones communicate.

## Edit /etc/asterisk/sip.conf

Define 2 SIP extensions. Go to the bottom of this file and add these lines:

```
[101]
type=friend
context=office
defaultuser=101
secret=112233
host=dynamic
qualify=yes
disallow=all
allow=ulaw

[102]
type=friend
context=office
defaultuser=102
secret=112233
host=dynamic
qualify=yes
disallow=all
allow=ulaw
```

## Edit /etc/asterisk/extensions.conf

Define new context ```office```. Go to the bottom of this file and add these lines:

```
[office]

exten = 101,1,Dial(SIP/101)
exten = 102,1,Dial(SIP/102)
```
