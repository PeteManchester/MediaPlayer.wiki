The new version of Raspbian (5/5/2015) includes changes to the driver for TI PCM5122 based sound cards, including the IQaudIO-DAC+ and HifiBerry DAC+. The name of the master volume mixer control has been changed with the result that MediaPlayer is unable to control the volume on the sound card. The fix is to make a small change to the configuration of the software used to play the audio.

**Note:** Other operating systems have incorporate these changes as well. A similar procedure will need to be performed on them in order to get the volume control working. If they use mpd then a similar procedure to that outlined below may be used.

### MPD

For MPD, find where the example ALSA device is configured as follows:

    audio_output {
        type            "alsa"
        name            "My ALSA Device"
        device          "hw:0,0"        # optional
        format          "44100:16:2"    # optional
        mixer_device    "default"       # optional
        mixer_control   "PCM"           # optional
        mixer_index     "0"             # optional
    }

Change `"PCM"` to `"Digital"` and restart mpd (using `'sudo service mpd restart'`). Check the end of the mpd log file (`/var/log/mpd/mpd.log`). If you have a single line like:

`Jun 06 22:00 : avahi: Service 'Music Player' successfully established.`

then mpd has succeeded in finding the volume control. If you also have a line like:

`Jun 06 21:55 : mixer: Failed to read mixer for 'My ALSA Device': no such mixer control: ...`

then it has not succeeded.

You may also want to comment out the "format" line to stop forcing the card to use the specified format.

The changes to the PCM5122 driver have also modified the range of the volume control. The card's master volume will be set to 80% at startup. Increasing the volume to higher levels now causes worse distortion than before the change. To prevent selecting volume levels where sound may be distorted, set both the startup volume and maximum volume in MediaPlayer to 80. The easiest way to do this is via the web UI at, for example, 192.168.1.1:8088

#### to do: mplayer