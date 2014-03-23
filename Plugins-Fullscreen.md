The fullscreen provides a way to show the currently playing track and some Metadata on an attached Screen. The screen is (at least in my case) a [TaoTronics Screen](http://www.amazon.de/gp/product/B0058S323Q/ref=oh_details_o02_s00_i01?ie=UTF8&psc=1), which is usually used in cars for backward looking cameras. Some additional "devices" are needed (e.g. [Power Unit](http://www.amazon.de/gp/product/B00AC29ZSE/ref=oh_details_o02_s00_i00?ie=UTF8&psc=1), and if you are not using a Raspberry Pi but another small ARM-Computer, with just HDMI and no Composite an [HDMI/Composite Adapter](http://www.amazon.de/gp/product/B00BUQOQCG/ref=oh_details_o02_s00_i02?ie=UTF8&psc=1).

To use the fullscreen application, you need to install X11 on your machine. Me is using ArchLinux, therefor the following commands will help:

```
root@raspberry:~# pacman -S xorg-server xorg-xinit xorg-utils xorg-server-utils
root@raspberry:~# pacman -S xf86-video-fbdev xterm
root@raspberry:~# pacman -S dbus xorg-xinit
root@raspberry:~# pacman -S gtk2
```

You need to make sure, that java is installed with "Swing" support, and not only headless (without this plugin, you could basically use the Headless install of java).

```
root@raspberry:~# pacman -S jre7-openjdk (java is needed anyway, but for MediaPlayer itself you could use jre7-openjdk-headless)
```

To start the X11 via an SSH connection, the following commands should be used:

```
export DISPLAY=:0.0
startx -- :0
```

At least for me it is quite important, that the screen stays on the whole time, therefor I have had to disable the screensaver stuff with the following commands (see [ArchLinux Wiki](see https://wiki.archlinux.org/index.php/Display_Power_Management_Signaling to disable screensaver:
) for additional details):

```
xset s off (seems to disable the screensaver completely, which is what we want)
xset -dpms
```

![Initial Screen](https://raw.githubusercontent.com/PeteManchester/MediaPlayer/master/com.upnp.mediaplayer/Diagrams/fullscreen_initial.jpg)
Initial Screen - Fullscreen after start of MediaPlayer

![Screen in Action](https://raw.githubusercontent.com/PeteManchester/MediaPlayer/master/com.upnp.mediaplayer/Diagrams/fullscreen_inaction.jpg)
In Action - Fullscreen during a Track playing

![Full Screen inclusive used device](https://raw.githubusercontent.com/PeteManchester/MediaPlayer/master/com.upnp.mediaplayer/Diagrams/fullscreen_full.jpg)
In Action 2 - Fullscreen during a Track playing, showing the Screen device as well