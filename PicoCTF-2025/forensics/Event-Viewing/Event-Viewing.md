# Event-Viewing

## Description
One of the employees at your company has their computer infected by malware! Turns out every time they try to switch on the computer, it shuts down right after they log in. The story given by the employee is as follows:\
They installed software using an installer they downloaded online\
They ran the installed software but it seemed to do nothing\
Now every time they bootup and login to their computer, a black command prompt screen quickly opens and closes and their computer shuts down instantly.\
See if you can find evidence for the each of these events and retrieve the flag (split into 3 pieces) from the correct logs!

Download the Windows Log file here
```
<Log File link>
```

## Solution
* __Step 1:__ Open .evtx file in Event Viewer

* __Step 2:__ Through a google search, I got to know that ```11707``` is the event ID used for logging a successful installation. So I filtered on this number. 
After a few clicks the entry "Totally_Legit_Software" showed up. I decided to investigate the logs before and after this event. 
The event right after this one had the ```event ID 1033``` (Msi installation log), and contained a base64 encoded string:
	```
	base64: cGljb0NURntFdjNudF92aTN3djNyXw==
	decoded: picoCTF{Ev3nt_vi3wv3r_
	```

* __Step 3:__ Knowing now that the flag is hidden in base64 strings, I looked for logs containing "==" (two consecutive equal to-signs) and found another entry with ```event ID 4657```, signifying the creation of a registry value.\
The description showed that "Totally_Legit_Software" had created a custom_shutdown.exe entry, to immediately shut down the system. 
This log also contained a base64 string:
	```
	base64: MXNfYV9wcjN0dHlfdXMzZnVsXw==
	decoded: 1s_a_pr3tty_us3ful_
	```

* __Step 4:__ Looking further into logs containing "\==" yielded no results. The first two logs were the only one containing "\==". Using the clue from the previous step, I filtered on "shutdown.exe" and came accross an entry logged approx. an hour after the first two events.
This shutdown event (```event ID 1074```) contained the last part of the flag:
	```
	base64: dDAwbF84MWJhM2ZlOX0=
	decoded: t00l_81ba3fe9}
	```

The three parts combined together:
```
picoCTF{Ev3nt_vi3wv3r_1s_a_pr3tty_us3ful_t00l_81ba3fe9}
```