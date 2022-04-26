[[img_v1.0/Audio-Main.jpg]]

The MSGEQ7  gives us 7 Fequency Bins from 16000 HZ to 63 HZ
And how many times it saw that fequency since the last frame.


## **Auto-Viz** 
<img src="https://raw.githubusercontent.com/wiki/Gerfunky/TinyPixelMapper/img_v1.0/audio-viz.jpg" width="200"> 

Tells the TPM to send the FFT results to you ever **VIZ FPS** dont put this up to high since some computers freeze when reciving to much info to fast. Hard coded Max 15 FPS

## Pull FFT Stats
Request an Info update

# How It works, The Trigger effect
Each BIN 0 to 7 has a Value from the MSGEQ7 **if** the **Value** is **over** the **Trigger** . Calculate **Result = VALUE - Trigger**

Then we can move the Result into a Color and FX BINs.

# Auto FFT
You can let the Trigger be automatically adjusted if you **enable Auto Trigger** for a Bin.

## Auto FFT MIN
What is the minimum value the Auto FFT whould be moved to.

## Auto FFT Max
Whats the Max the Auto FFT should me moved to.

# Multyply RGB by
This Multiplies the Result of the RGB Bins by this setting before creating the Color.

[Color Result](https://github.com/Gerfunky/TinyPixelMapper/wiki/Audio--Color---Result) 


