### [ [Home](https://github.com/cwgphillips/snippets/wiki/Home) ]

>[!Tip] 
> Netatalk is a great way to see the folder structure and content of the RPi in Finder. 
> 
>This is particularly helpful when writing code on the lower-power RPi Zero devices. You can open VS Code and open the folder as you would normally in VS Code without having to use VS Code's ssh connection into the RPi. 
>
>I've found using the VS Code ssh connection to be temperamental as well as using large amount of memory on the RPi Zero.
>
>HOWEVER, you can't then use VS Code to debug as it doesn't have access to `/usr` directory where the python application is located.

## Install netatalk
On the Raspberry Pi terminal:
```
sudo apt-get install netatalk
```

## Edit the config file
```
sudo nano /etc/netatalk/afp.conf
```
Edit the content to something like:
```
;
; Netatalk 3.x configuration file
;

[Global]
; Global server settings

[Homes]
basedir regex = /home

[$h]
home name = $h

; [My AFP Volume]
; path = /path/to/volume

; [My Time Machine Volume]
; path = /path/to/backup
; time machine = yes
```

## Restart netatalk service
```
sudo systemctl restart netatalk
```

## Access in Finder
To then see the content of the RPi's filesystem in Finder, open finder and look for your RPi listed by _hostname_ under the _Locations_ on the left of the window.

You then need to connect to the RPi. Look for the _Connect_ button in the top right of the window.

Log into the RPi using the RPi's username and password.

