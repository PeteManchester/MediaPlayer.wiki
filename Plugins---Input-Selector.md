This plugin if for the Raspi only, because it uses the GPIO.

This plugin allow you to configure Input Sources for the MediaPlayer, these are displayed in a suitable Control Point such as Kinsky and when the input source is selected a configurable GPIO pin is taken high. This can be used to drive relays which allow the source to be connected to the Amplifier.

The sources are configured in the InputSources.xml file which should be located in the mediaplayer directory.

The CustomInputSource.jar should be located in the mediaplayer/plugins directory.

The format of the xml is very easy:   
'name' is the name you want displayed in the Control Point.  
'type' can be either PlayList, Radio or Custom.  
'GPIO_PIN' is the GPIO Pin which will be taken high when that input is selected. 

There is also configuration for a standby_pin that will be high when not in standby and low when in standby, this could be used to switch on an off external equipment such as an amplifier.

All Pin Number refers to the WiringPi pin numbering scheme.     

```  
<?xml version="1.0" encoding="UTF-8"?>
<Sources default_pin="7" standby_pin="16">
	<Source>
		<name>PlayList</name>
		<type>Playlist</type>
		<GPIO_PIN>9</GPIO_PIN>
	</Source>
	<Source>
		<name>Radio</name>
		<type>Radio</type>
		<GPIO_PIN>9</GPIO_PIN>
	</Source>


	<Source>
		<name>Laptop</name>
		<type>Analog</type>
		<GPIO_PIN>5</GPIO_PIN>
	</Source>

	<Source>
		<name>Home PC</name>
		<type>Analog</type>
		<GPIO_PIN>6</GPIO_PIN>
	</Source>

	<Source>
		<name>iPod</name>
		<type>Analog</type>
		<GPIO_PIN>7</GPIO_PIN>
	</Source>

	<Source>
		<name>DAB Radio</name>
		<type>Analog</type>
		<GPIO_PIN>8</GPIO_PIN>
	</Source>

</Sources>
```  