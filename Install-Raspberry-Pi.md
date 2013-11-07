The MediaPlayer can be installed on either Raspian Wheezy HardFloat or Raspian Wheezy SoftFloat.

If you are not sure which version to use, choose the HardFloat version, which from version 2013-09-25-wheezy-raspbian has Java pre installed.

To check if you have Java installed enter

`java -version`

Once you have Java installed you can start the installation.

Install MPD

`sudo apt-get install mpd`

Install MPlayer

`sudo apt-get install mplayer`

Or if you already know if you are going to use you don't need to install both, just the one you want to use. 

Copy the Release/mediaplayer folder to the /home/pi/ directory (this should include the mediaplayer_lib directory)

Change directory to /home/pi/mediaplayer

`cd /home/pi/mediaplayer`

Make the run.sh executable

`sudo chmod +x run.sh`

To test run the mediaplayer

`sudo /home/pi/mediaplayer/run.sh`

Some people have experienced issue with ^M characters being present in the run.sh after copying on the raspi (seems to be when copying from a Mac). You can check by using vi (sorry!!), if they are present you need to edit them out.

Or you can create your own run.sh by using nano, enter the text:

```
#!/bin/sh

DIRNAME="$( dirname "" )"
cd "${DIRNAME}"
java -jar /home/pi/mediaplayer/mediaplayer.jar &
_wlanexist=$(ifconfig | grep wlan) || true
if [ "$_wlanexist" ]; then
	iwconfig wlan0 power off
fi
exit 0
```

To make the MediaPlayer start when the raspi starts make the following change:

`sudo nano /etc/rc.local`

And add the line:

`/home/pi/mediaplayer/run.sh`

For example:

```
# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi
iwconfig wlan0 power off
/home/pi/mediaplayer/run.sh
exit 0
```
