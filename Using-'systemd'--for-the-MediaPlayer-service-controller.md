Just some quick notes on how to use systemd to start and stop mediaplayer.

On a Wheezy version of Raspi you will need to install systemd first

```
sudo apt-get update  
sudo apt-get upgrade  
sudo apt-get install systemd
```

Once it is installed edit the `/boot/cmdline.txt` adding `init=/bin/systemd` to the end

`sudo nano /boot/cmdline.txt`

`dwc_otg.lpm_enable=0 console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait init=/bin/systemd`  

Then reboot  

You can then check if systemd had been installed properly by using the command

`systemctl list-units`  

A script needs to be created in /etc/systemd/system, I called the script `mediaplayer.service`.

A very basic script looks like this:

```
[Unit]
Description=MediaPlayer

[Service]
ExecStart=/home/pi/mediaplayer/run_systemd.sh

[Install]
WantedBy=multi-user.target
```

Make this script executable 

`chmod 755 mediaplayer.service`


Then in the `/home/pi/mediaplayer` directory create a new script called `run_systemd.sh'  

A very basic script looks like this:

```
#! /bin/sh
DIRNAME="$( dirname "$0" )"
cd "${DIRNAME}"
exec java -jar "${DIRNAME}"/mediaplayer.jar
```

Make this script executable

`chmod 755 run_systemd.sh`  

Then you should be able to start and stop your service using the following commands:

```
systemctl start mediaplayer.service
systemctl stop mediaplayer.service
systemctl restart mediaplayer.service
```

To enable MediaPlayer to start at bootup use the commad  

`systemctl enable mediaplayer.service`

To disable MediaPlayer starting at bootup use the command  

`systemctl disable mediaplayer.service`

