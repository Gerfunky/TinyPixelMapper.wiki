![TinyPixelMapper TouchOSC Settings Page](https://github.com/Gerfunky/TinyPixelMapper/blob/master/extras/img/TouchOSC/settings.PNG)

This is The main device Settings page.  
Press the **REFRESH** button to pull the settings from the device.



#IP
**Save** the Settings.

**Static IP** Use DHCP if deselected, If selected use the *IP* as the static ip address.

**AP Mode** Configure it to Make a AP with the SSID of the Hostname field. Password = love4all. Requires a reboot to work.


**IP**, **Subnet Mask**, **Default Gateway**, **DNS Server** are all for the configuration for the Static IP settings or when running in Access point Mode.



# General Buttons
**Refresh** Pull the latest info for this page from the device.

**RSSI** Get how good the wificonection is in client mode

**FPS** Get the current FPS.

**Free Heap** Get the amount of free memmory


# Right Side Config box (Yellow)
##Buttons
**DEL ALL** Deletes all saves use with caution!! 

**Save** Save all the setting inside the yellow box

**Reboot** Reset the device

##FFT
The device can be a master or slave FFT device. Master is it gets the FFT data locally from a Teensy at the moment when we update to esp32 there wont be a need for a teensy anymore. A slave device listens on the network for Multicast packets with fft data and then displays it. 

**FFT enabled** Enable FFT 

**Master/slave** On = master mode, off = slave mode.

**UDP-MC-send** If on and in master mode send out the FFT packets into the network? 

##Led Types
Select with Led to use WS2812b or APA102.


##Debug Config
**HTTP Server** Switch the HTTP server on or off to save resources.

**Debug Serial** Write the debug information into the serial port, switch off to save resources when not debugging.

**Debug telnet** Write the debug information to the telnet port into the verbose messages.


##Brightness settings
**Max Brightness** Limit the max bithness to a value from 0-255

**Startup Brightness** What to set the master to at boot.



#Artnet
**Enable Artnet** switches Artnet mode on (no reboot) or off ( reboots).

**Start-Universe** What univese to start at (maybe offset by 1 in some application we start here at universe 0)

**NR. Universes** How many universes 1-4.
 




TODO more info.