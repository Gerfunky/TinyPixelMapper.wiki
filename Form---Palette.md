[[img2/12-Forms-ADV-pal.jpg]]

**A pallete has 4096 index points/Colors (0 to 4095)**
Each Form has an Index of where it is in the Palette.

##  Compression 
How much to Squeeze/Compress the pallete. Or in other words how much to jump in the index on when going from one led to the next in the Form.
### Calculating the correct compression
If i have a form that has 100 LEDS and i want to show the entire Palette on those 100 LEDS we calculate as follows **4096/100 = 41** 
Good numbers so that the Main 16 colors are hit correctly are 2,4,8,16,32,...... Basically the Binary system numbers.

## Speed
How fast to move the index of the first Led on each frame, Or in other words how fast rotate trough the Palette.
Good numbers so that the Main 16 colors are hit correctly are 2,4,8,16,32,...... Basically the Binary system numbers.

## Speed or Bin
Here you can choose to use a FX FFT BIN to select the speed. this will override the Speed setting.

## Offset Index
How much to offset the index when starting this save or hitting reset index. You can use this to allign the output with forms of diferent lenghts or if you want a Form to be in a different part of the pallete at start.

## Blend
Hard blend ( only 16 colors)  or Claculate the values between the configured colors of the Palette.

## Palette 
What Palette to use for the Form

# Reset Index
when changing Speed or compression while the system is running the output will not be alligned correctly therfore press reset index to see what it looks like when starting again. 

**Pulse,Mirror,Reversed,Mix,Trigger,Level** goto [Forms](https://github.com/Gerfunky/TinyPixelMapper/wiki/Form---Forms) and [Advanced](https://github.com/Gerfunky/TinyPixelMapper/wiki/Form---Advanced)



