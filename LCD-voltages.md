This 320x240 LCD takes 5 volts for logic, and somewhere around -21 volts for the contrast.

The backlight takes around 4.2 volts, more or less, depending on the current. 200mA seems like a good brightness level.

_**From my old notes:**_  
At room temperature, the minimum Vee to get a visible display is -19.7 volts. At this voltage, the black dots are barely visible. The maximum Vee voltage is -22.7, which gives a very dark display with black dots just discernable.
The display is completely black at -23.6 volts and completely light at -19.3 A Vee of -20.7 gives a good display.

LM317 resistor values:  
19.5V: r2/r1 = 14.6  
20.7v: r2/r1 = 15.6  
22.7V: r2/r1 = 17.2  
  
r1 = 385 ohms, r2 = 5620 ohms + 1K potentiometer  
Common values: r1 = 392, r2 = 5K62 + 1K pot  
This gives a range of -19.2 to -22.3 volts.
