Asterisk console commands 
=========================

Entering asterisk console:

```
asterisk -r
```

or

```
asterisk -rvvv
```

Exit from asterisk console by pressing ```Ctrl+C``` or type ```quit```.

Commonly used asterisk console commands:

Commands                                       | Descriptions
---------------------------------------------- | ------------
sip show peers                                 | Display SIP peers
sip show peer [sip account name/number]        | Display specific SIP peer
sip show users                                 | Display SIP users
sip show user [sip account name/number]        | Display specific SIP user
sip show registry                              |
sip show settings                              |
sip set debug on/off                           |
sip set debug ip [IP address we want to debug] |
sip set debug peer [sip account name/number]   |
sip reload                                     |
dialplan show                                  |
dialplan show [dialplan context]               |
dialplan reload                                |
core show channels                             |
core show settings                             |
core show translation                          |
core show channeltypes                         |
core show uptime                               |
core set verbose [verbosity level]             |
core restart/stop now                          |
core restart/stop when convenient              |
core restart/stop gracefully                   |
reload                                         |
