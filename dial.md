#Cheap Digital Dial 
![](https://github.com/eadf/esp8266_bitseq/blob/master/doc/dial.jpg)

# serial protocol

![](https://github.com/eadf/esp8266_bitseq/blob/master/doc/dial-13.22278mm.png)

It sends a package of 2*24 bits every 131ms. MSB first. On falling edge of the clock.

Bit 0-23 contains a signed integer that has a 'zero offset' e.g. whenever you press '0' the value of the int will be zero.

Bit 24-47 contains a signed integer that isn't offset by zero.

I'm counting bits from the end of the block. 
Like this: bit 0 = last sent (lsb), bit 47 = oldest (msb)

The value sent over serial does not seem to be in any know unit of measurment. It's just raw data.
To convert it to mm i estimated the multiplier constant to be 1.239770. This might have to be adjusted.

Unlike the caliper the serial data does not seem to contain any information about what unit of measument the LCD is displaying.

#circuit

The interfacing hardware is identical to the [caliper](caliper). Look at this [blog](https://hackaday.io/project/511-digital-dial-indicator-cnc-surface-probe/log/814-the-digital-dial-indicator-and-how-to-read-from-it) too see how the pins are arranged.

