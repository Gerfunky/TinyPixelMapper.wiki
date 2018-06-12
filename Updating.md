If the unit is running already and has the formatted and populated File system (SPIFFS) it is possible to update the unit over HTTP or Arduino OTA.

## Arduino OTA 
If your Arduino is setup correctly that you can compile and upload the Firmware the unit will show up in the Ports section of Arduino.

## Update over commandline!
install arduino 1.8+
follow installation instructions on https://github.com/espressif/arduino-esp32 
enter the command below:
[code]%userprofile%\documents\Arduino\hardware\espressif\esp32\tools\espota.exe -i IP-OF-ESP32 -p 8266 --auth= -f PATH-TO-BIN/NAME-of-BIN.bin [/code]


## HTTP update **** NOT WORKING ON ESP32!  @ the moment use command line!***
Another way is to upload the binary directly to a unit if the http server is enabled. Goto http://IP-ADDRESS/update select the binary and upload it.



 