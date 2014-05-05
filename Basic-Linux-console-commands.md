Basic Linux console commands
============================

File and directory operations
-----------------------------

Commands | Functions
-------- | ---------
ls       | list file or directory
pwd      | show the present working Directory
cd       | change Directory
mkdir    | make directory 
touch    | create an empty file
rmdir    | remove empty directory
rm       | remove file or empty directory
rm -rf   | remove non-empty directory
cp       | copy files 
cp -rR   | copy directory and its content
mv       | move files 
cat      | display the content of file to output
chmod    | change file permissions
chown    | change file ownerships

Filters and tools
-----------------

Tools     | Descriptions
--------- | ------------
more      | filter the output at one page at a time
less      | a better ```more```
tail      | open a file and follow its updates
tee       | receive input from file and save it on another
grep      | filter the output based on search criteria
cut       | cut the output based on delimeters
awk / sed | advance string manipulation
clear     | clear the console
history   | get the list of commands you have typed before

Example of using cut and sed:

Get IP address of extension 20001

```
asterisk -rx 'sip show peers' | grep 20001 | sed 's/  */\ /g' | cut -d' ' -f2
```

User management tools
---------------------

Tools               | Descriptions
------------------- | ------------
passwd              | change password
useradd / adduser   | add new user
userdel             | delete user
usermod             | modify user
groupadd            | add group
groupdel            | delete group
groupmod            | modify group

Text editors
------------

Editors      | Descriptions
------------ | ------------
vi / vim     | Linux native text editor
nano         | Ubuntu text editor
mc / mcedit  | Midnight Commander text editor

vi or vim commands
------------------

Commands       | Descriptions
-------------- | ------------
```<INSERT>``` | start editing by pressing INSERT button
i              | just like ```<INSERT>```
:w             | write to file or save
:wq            | save and quit
:q!            | quit and discard
dd             | delete entire line
