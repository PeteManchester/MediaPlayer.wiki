The MediaPlayer can be installed on either Raspian Wheezy HardFloat or Raspian Wheezy SoftFloat.

If you are not sure which version to use, choose the HardFloat version, which from version 2013-09-25-wheezy-raspbian has Java pre installed.

To check if you have Java installed enter

`java -version`

Once you have Java installed you can start the installation.

Install MPD

`sudo apt-get install mpd`

Install MPlayer

`sudo apt-get install mplayer`

Copy the Release/mediaplayer folder to the /home/pi/ directory (this should include the mediaplayer_lib directory)

Change directory to /home/pi/mediaplayer

`cd /home/pi/mediaplayer`

Make the run.sh executable

`sudo chmod +x run.sh`

To test run the mediaplayer

`sudo /home/pi/mediaplayer/run.sh`

