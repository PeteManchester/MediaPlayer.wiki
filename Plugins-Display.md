This page is for the badly named LCD Display plugin.

It is for the Rapsi only because it uses the GPIO.  

It uses a standard HDD44780 compliant display.

In my case I used a OLED from Maplin [OLED 20x2](http://www.maplin.co.uk/alphanumeric-oled-character-displays-787316)

![](http://i.imgur.com/DPVST6T.jpg)  

To install the plugin:  
Create directory called 'plugins' (if not already created) in the mediaplayer directory (/home/pi/mediaplayer).  
In the plugins directory create a folder called 'LCDDisplay' (can be any name you want).  
Copy the LCD.xml and LCDDisplay.jar file into the LCDDisplay folder.  
Restart mediaplayer.  
MediaPlayer should now detect the new plugin, this can be seen in the log file:  

[main] DEBUG [org.rpi.os.OSManager] Attempt to Load Plugin: LCDDisplay.jar file:/home/pi/mediaplayer/plugins/LCDDisplay/LCDDisplay.jar
[main] DEBUG [org.rpi.plugin.lcddisplay.LCDDisplayImpl] Init LCDDisplayImpl
[main] DEBUG [org.rpi.plugin.lcddisplay.LCDDisplayImpl] Find Class, ClassName: org.rpi.plugin.lcddisplay.LCDDisplayImpl



Here is the connection diagram for the LCD (I've just discovered [Fritzing](http://fritzing.org/))

Because I used an OLED display I don't need any connections for the display contrast or +V or Ov for the LED power  

![](http://i.imgur.com/00WkxRU.png)  

[Midas OLED DataSheet](http://www.farnell.com/datasheets/1485419.pdf)  

[Midas OLED DataSheets](http://www.midasdisplays.com/products/character-17.page)


