# Cheap Chinese digital caliper

![](https://github.com/eadf/esp8266_bitseq/blob/master/doc/caliper.jpg)

# serial protocol
![](https://github.com/eadf/esp8266_bitseq/blob/master/doc/caliper-serial.png)

It sends a package of 24 bits every 126ms. MSB first on rising edge of the clock.

* Bit 23=high indicate inches.
* Bit 20=high indicates negative values. 
* Bit 19 to 0 is 100\*\(measured value in mm\) or 2000\*inch measurment.

I'm counting bits from the end of the block. 
Like this: bit 0 = last sent (lsb), bit 23 = oldest (msb)

# circuit
The caliper runs at about 1.5V so some cuircutry is needed to read the data.

You can power the caliper with two diodes and a 400:ish ohm resistor. Try to find diodes that has a combined voltage drop of about 1.5volt. 

A description on how to build an [inverting amplifier can be found at this blog](https://sites.google.com/site/marthalprojects/home/arduino/arduino-reads-digital-caliper). This signal can be used by the code if you just flip a boolean indicating negative logic. 
Or you can connect the signal to a inverting schmitt trigger interver (SN74HC14N or similar) and you'll get a non-inverted clean signal.
 