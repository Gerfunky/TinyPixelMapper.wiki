[[img_v1.0/Strips/strips.jpg]]

# Strips
On the TinyPixelMapper we do Line mapping not Matrixes. That means you section your leds into Strips. An effect will always play from a start led over the Number of Leds in that Strip.  
During the Calculation phase it will start with the leftmost Strip of a page and them move to the Right.

The Picture above shows the TOP section of every effect. It is devided into 3 Rows.

 ****Warning****   Strips will allways be saved in a Pattern but only loaded from the save if [ConfLoad overrides Lampconfig](https://github.com/Gerfunky/TinyPixelMapper/wiki/Master---Play#confload-overrides-lampconfig-toggle) is enabled.

## Refresh
This button Refreshes the Page. Is only visable if [Maual Reefresh](https://github.com/Gerfunky/TinyPixelMapper/wiki/Master---Play#manual-refresh-toggle) is disabled.

## Led
This Led indicates the Comunication Status. While it flashes Redish we are still reciving new info. once Green the TPM has finished sending.

## 1 Row Calculate Button
These are little buttons to help you. If you press it it will automatically calculate the correct Start led for this Form based on the values to the left of it.

## 2 Row Start Led
This is the Start led for this Strip.

## 3 Row Nr of leds
This defines the length of the Strip. How many leds does it have.
