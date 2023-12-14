### [ [Home](https://github.com/cwgphillips/snippets/wiki/Home) ]

## Generate Key

On the computer you want to access the RPi from, in terminal: 
```
ssh-keygen
```


>[!Note]
>If you call your key something other than the default, you may need to add this to your _ssh agent_ running on you main computer. Equally your ssh agent may not be running and you may need to start it. So, to start the ssh agaent:
>```
>eval "$(ssh-agent -s)"
>```
>Add the custom named key:
>```
>ssh-add ~/path/to/your/custom/named/key
>```
>To see a list of added keys
>```
>ssh-add -l
>```



## Copy ssh key to RPi
Then copy these to the RPi you want to connect to without having to enter a password in future (although you will need to when copying the key over). 

Here we are assuming the username is _pi_ and default hostname of _ raspberrypi_:


```
ssh-copy-id pi@raspberrypi.local
```

>[!Note]
>If you saved the key as custom name or location, you'll need to specify this when copying across, e.g.:
>```
>ssh-copy-id -i ~/path/to/your/custom/named/key pi@raspberrypi.local
>```


## Connect to the RPi using ssh key

Then test:
```
ssh pi@raspberrypi.local
```