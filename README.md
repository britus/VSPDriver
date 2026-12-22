# VSPDriver - Virtual Serial Port for macOS

This is a macOS DriverKit driver extension (macOS DEXT). The driver extension is fully functional and creates BSD-style devices, such as /dev/cu.vsp1, /dev/tty.vsp1, and so on. It is embedded within a user-interface application 'Virtual Serial Port Controller' that provides numerous options for controlling the VSPs.

## Get Started

- [Virtual Serial Port Home Page](https://vsp.eofsl.com)

## Beta / Release Archive

- [All releases](https://github.com/britus/VSPClient_Releases)

## Log Files and Tester

Create a small script which filter all VSPxxx messages.

```
#!/bin/sh

## Watch VSPDriver activity by log stream
filter="VSPDriver|VSPUserClient|VSPSerialPort"

sudo log stream --level debug \
    --color always \
    --style compact \
    --predicate 'process == "kernel"' | egrep ${filter}
```

## Serial Port List
![Serial Port List](https://github.com/britus/VSPDriver/blob/master/Screens/screen_1.png)
## Port Link List
![Port Link List](https://github.com/britus/VSPDriver/blob/master/Screens/screen_2.png)
## Port Link List (multi target S<>L+L)
![Port Link List (multi target S<>L+L)](https://github.com/britus/VSPDriver/blob/master/Screens/screen_2a.png)
## Port Link List (multi target S<>L<>L)
![Port Link List (multi target S<>L<>L)](https://github.com/britus/VSPDriver/blob/master/Screens/screen_2b.png)
## Driver Options
![Driver Options](https://github.com/britus/VSPDriver/blob/master/Screens/screen_3.png)
## Test Terminal
![Test Terminal](https://github.com/britus/VSPDriver/blob/master/Screens/screen_4.png)
## Test Terminal with scripting
![Test Terminal with scripting](https://github.com/britus/VSPDriver/blob/master/Screens/screen_5.png)
## Test Loop with CoolTerm (multi target)
![Loop with CoolTerm](https://github.com/britus/VSPDriver/blob/master/Screens/screen_6.png)
