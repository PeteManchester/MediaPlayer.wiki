
Change directory to /home/pi

`cd /home/pi`

If the ohNet directory already exists delete it

`rm -r ohNet`

Clone from GitHub

`git clone https://github.com/openhome/ohNet.git`

`cd /home/pi/ohNet`

Set the JAVA_HOME

`export JAVA_HOME="/usr/lib/jvm/jdk-7-oracle-armhf"`

`make ohNetJavaAll`

Go and have a cup of tea....

Now Openhome seem to have split the required classes between two different libraries, ohnet and ohnet-genertated

http://forums.openhome.org/showthread.php?tid=1373&pid=2749
http://forums.openhome.org/showthread.php?tid=1339

The libraries can be downloaded from here:

http://www.openhome.org/releases/artifacts/ohNet/

http://www.openhome.org/releases/artifacts/ohNetGenerated/

