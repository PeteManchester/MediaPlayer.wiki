There is a test version of MediaPlayer that implements a Songcast Receiver.

The additional config options for the Songcast Receiver in the app.properties file are:

```
java_soundcard_suffix=[PLUGHW:0,0]--PRIMARY SOUND DRIVER  
songcast.latency.enabled=true;
mediaplayer_enable_receiver=true  

```

The Songcast Receiver uses a  Java Sound Player, which is used just for the Songcast and Airplay receivers, all other channels still use either MPD or mplayer. By default the Songcast Receiver will output the sound to the Headphone socket and so this option can be used to direct the audio output to a DAC, this has only been tested with USB DACs but should also work with I2C DACs.

At startup MediaPlayer will write the name of the available Audio Devices to the log file, for example:

```
2014-03-07 16:46:40,224 [main] INFO  [org.rpi.main.StartMe] Available Audio Devices:
2014-03-07 16:46:40,430 [main] INFO  [org.rpi.main.StartMe] 'ALSA [default]'
2014-03-07 16:46:40,431 [main] INFO  [org.rpi.main.StartMe] 'ALSA [plughw:0,0]'
2014-03-07 16:46:40,432 [main] INFO  [org.rpi.main.StartMe] 'UD110v2 [plughw:1,0]'
2014-03-07 16:46:40,432 [main] INFO  [org.rpi.main.StartMe] 'Port ALSA [hw:0]'
2014-03-07 16:46:40,434 [main] INFO  [org.rpi.main.StartMe] 'Port UD110v2 [hw:1]'
2014-03-07 16:46:40,434 [main] INFO  [org.rpi.main.StartMe] End Of Audio Devices
```

The active device on linux is usually the one that ends with [plughw:0,0] as configured in the option 'java_soundcard_suffix'  

The option `songcast.latency.enabled` is used to set the playback mode, if latency is enabled then the Songcast Receiver will try to implement the latency value sent by the Songcast Sender. If latency is disabled then the Songcast Receiver will just play the audio as soon as it arrives from the Sender.

The Songcast Sender can be set to use either Multicast or Unicast, MediaPlayer can work with either protocol. In testing I found that when using Multicast my Wifi network traffic would be swamped, virtually disabling my Wifi.

With Unicast there is an extra protocol involved where the Sender will send the audio to one Receiver, if another Receiver then registers with the Sender, the sender will nominate one Receiver as a peer and the others as slaves, the peer will forward the audio onto the slaves. There is some slight delay whilst the peer and slaves are nominated and also if a peer leaves another slave is then promoted to a peer, which interrupts play back for a few seconds.

Due to the high CPU requirements of Songcast unfortunately there is no logic to synchronise the Songcast streams. The streams may drift out of sync, the best way to re synch normally is to pause the Songcast source.

