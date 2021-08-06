![TinyPixelMapper HTML editor Page](https://github.com/Gerfunky/TinyPixelMapper/blob/master/extras/img/httpd/editor.png)

You can reach the editor by opening a browser to http://IP.of.device/edit.
Since it needs to load a javascript ACE editor it can take some time. be Patient. 

You can Upload config files over curl or the Editor make sure to put them in the conf folder!

`curl -F "file=@0.playConf.txt;filename=conf/0.playConf.txt"  "http://172.16.222.23/edit"`


## Configuration files
The configuration files for device configuration is stored in the folder conf/

**conf/wifi.txt** is the Wifi Network configuration. You can set things like the Hostname/APname, IP, SSID, ntp server.

**conf/0.device.txt** is the configuration for **LED Type** **Max/Start Bri** and the switches from the settings page ( HTTP, debug FFT...)

**conf/artnet.txt** is the artnet config

**conf/NUMBER.playConf.txt** are the saves 0-15 on the master page

You can also edit the config files manually for example to change the SSID or Password over the computer.
Or change the Hostname to something else.
