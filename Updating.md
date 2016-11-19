#Updating
If the unit is running already and has the formatted and populated File system (SPIFFS) it is possible to update the unit over HTTP or Arduino OTA.

## Arduino OTA 
If your Arduino is setup correctly that you can compile and upload the Firmware the unit will show up in the Ports section of Arduino.

## HTTP update
Another way is to upload the binary directly to a unit if the http server is enabled. Goto http://IP-ADDRESS/update select the binary and upload it. 