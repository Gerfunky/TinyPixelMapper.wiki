Here are all the Settings that can be found on multiple Layers.


[[img_v1.0/Strips/general.jpg]]

# RUN / ON
This switches the FX on for the Strip in a specific layer. Make shure the layer is selected in the Layer Order the Master Play Page.

# Mix Settings

## Pulse
All Leds do the same as thing the first led in the Line.

## Mirror
Mirror the Strip 

## Reverse
Reverse Direction

## Mix
Select howto Mix this form into the previus layers.
* Modes: 
  * ADD 
  * SUBTRACT 
  * MULTIPLY
  * MASK
  * AVARAGE
  * DIFF
  * HARD MIX
  * Overlay
  * Screen
  * Glow
  * Exclusion
  * Negation
  * Phönix
  * Reflect
  * Darken
  * Lighten
  * Linear Burn
  * Color Burn
  * Linear Dodge
  * Color Dodge
  * Hard Light
  * Vivid Light
  * Pin Light
  * Linear Light
  * Soft Light
  * OR
  * XOR
  * AND 
  * Replace (do not mix just Replace, good for checking)
  * Ignore (Dont Mix this layer onto the Output. Wastes CPU cycles since we are still calculating but good for checking the difference if its on or off)


## Trigger Bin
What FFT FX bin to trigger from. If the Bin returns anything higher than 0 it will enable the output.  The Strip must have RUN selected but will only display if the BIN triggers.

***
# Master Level

<img src="https://raw.githubusercontent.com/wiki/Gerfunky/TinyPixelMapper/img_v1.0/Strips/stripMaster.jpg" width="100"> 

The Big Slider on the left labeld MASTER LVL. Scales down the Output of all Strips in the Layer.

# Level
[[img_v1.0/Strips/level.jpg]]
How much to mix into the output, scaled by Master level for that layer.


## Level DropDown
You can also override the value with an FFT BIN(dropdown), The BIN result will be used as the level.
This will **DISABLE** the **LEVEL** Slider.

# Reset Index
<img src="https://raw.githubusercontent.com/wiki/Gerfunky/TinyPixelMapper/img_v1.0/Strips/ResetIndex.jpg" width="100"> 

Some FX such as Paletes or Rotate use Indexes to know where they are in the animation. If you change values that are used for the calculations you need to reset the index back to the initial Values to make shure that it will look the way you want to on next load. 

**This Button effects All Layers and not just the one you are editing.**

