There are many different ways to install Java.

The easiest way is to use the command

sudo apt-get install oracle-java7-jdk

But older versions of Raspi might not support this.

Below is another way to install Java if the above method doesn't work (the version numbers may change)


Download from - http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
copy to /home/pi directory
sudo mkdir -p -v /opt/java
tar xvzf ~/jdk-7u45-linux-arm-vfp-hflt.gz
sudo mv -v ~/jdk1.7.0_45 /opt/java
rm ~/jdk-7u45-linux-arm-vfp-hflt.gz
sudo update-alternatives --install "/usr/bin/java" "java" "/opt/java/jdk1.7.0_45/bin/java" 1
sudo update-alternatives --set java /opt/java/jdk1.7.0_45/bin/java
JAVA_HOME="/opt/java/jdk1.7.0_45"