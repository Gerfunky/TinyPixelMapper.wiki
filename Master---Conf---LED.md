[[img2/03-Master-Config-Led.jpg]]

***

Any changes on this page require a **SAVE** and **REBOOT** for them to take effect.

# Data Mode

## Led Mode **MIRROR**
In Mirror mode all lines start at led 0 and output the same pattern.

### Mirror Mode NR Leds 
Limit this to the longest line you have connected to one of the outputs. Since if you set this to max we will allway output that amout of LEDS and slow leds (WS2812) will limit the FPS allot. For WS2812 dont go over 680 LEDS. 
For APA102 you can connect more leds, depending on the **APA102 DATARATE** 

  

## Led Mode **LINE**
In Line mode they are in a Line one after the other. So that each output can do its own thing. 
So you need to set the Nr of leds for each data Line Correctly 
the correct starled for that output. ( MAX 2720 SUM of all Lines).
You can press the **Calc Start Led** button to help you select the correct start Position for that line. 

## LED Types
More Led types will be added since FastLed supports a lot more.

|ModeNr| Mode | led_type | Data Lines |
|-----|------|----------|------|
|0| Mix Mirror |     MIX | Data1 + CLk 1 = APA102 ; Data3 = WS2812 ; Data4 = SK8622 |
|5| Mix Line	  |	    MIX | Data1 + CLk 1 = APA102 ; Data3 = WS2812 ; Data4 = SK8622 |
|1| Line   |  APA102 | Data1+CLK & Data3+Data4(clk) = APA102 |
|2| Mirror |  APA102 | Data1+CLK & Data3+Data4(clk) = APA102 |
|3| WS2812b Line   | WS2812b | Data1 to Data4 = WS2812b |
|4| WS2812b Mirror | WS2812b | Data1 to Data4 = WS2812b |


## APA102 DATARATE
Select how fast to send  data to the APA102 or compatible, if you have bad connections or long lines this can help to get the glich out. But slows down the transmission so the max number of LEDs you can connect gets reduced.
(reboot required)

## Max Brightness 
Here you can limit the MAX output for all lines. This will scale down the Max, not gate it. 

## Data 1-4 On
Select what Data outputs are enabled (reboot required) .

## Start Led (Data Line)
What is the first led for that line in Line Mode.

## Calc Start Led
If you enterd the NR Leds for the line before it will calculate the New start led for you. 

## NR of Leds (Line Mode)
Select how many leds are connected to each line.

