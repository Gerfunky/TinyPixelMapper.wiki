[[img2/13-Forms-ADV-FFT.jpg]]

Every frame we Recive a Color result from the FFT and put it into a buffer. at position 0 in the buffer we have the newest color result. 

So on a From we basically see the FFT data history starting with the newest information on the first led.

## Extend
If we extend by 1. Each color in the history will fill 2 leds.

## Offset 
move the first led back in time :) We basically shift the first led down the FFT history. Can be used for allignement of output.

**Pulse,Mirror,Reversed,Mix,Trigger, Level, Run** goto [General](https://github.com/Gerfunky/TinyPixelMapper/wiki/Form---General)
