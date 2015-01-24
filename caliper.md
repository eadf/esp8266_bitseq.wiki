# Cheap Chinese digital caliper

![](https://github.com/eadf/esp8266_bitseq/blob/master/doc/caliper.jpg)

# serial protocol
![](https://github.com/eadf/esp8266_bitseq/blob/master/doc/caliper-serial.png)

It sends a package of 24 bits every 126ms. MSB first on rising edge of the clock.

* Bit 23=high indicate inches.
* Bit 20=high indicates negative values. 
* Bit 19 to 0 is 100\*\(measured value in mm\) or 2000\*inch measurment.

I'm counting bits like this: bit 0 = last sent (lsb), bit 23 = oldest (msb)