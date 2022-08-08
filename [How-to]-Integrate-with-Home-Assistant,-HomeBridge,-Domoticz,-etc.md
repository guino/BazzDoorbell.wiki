To integrate motion detection events and/or door push events with your camera/doorbell you'll need the following:

-Download the mqqt_log_parser.zip from this post: https://github.com/guino/BazzDoorbell/issues/4#issuecomment-740644879 -- unzip it on the root of your SD card -- if you have trouble running mosquitto_pub (i.e. armv5 device) you can try one of these versions:
* https://github.com/guino/BazzDoorbell/issues/35#issuecomment-1046337300
* https://github.com/guino/BazzDoorbell/issues/59#issuecomment-1023517550

(adjust parameters in log_parser.sh accordingly)

-In custom.sh you have to change the line from `/mnt/mmc01/ppsapp &` (there's only one line exactly like that almost at the bottom of the file), to be this instead: `/mnt/mmc01/ppsapp 2>&1 | /mnt/mmc01/log_parser.sh /dev/null &`

-(Home Assistant) you'll need to configure it according to this guide: https://github.com/guino/BazzDoorbell/issues/8 (some of the steps will already be done from above)

-(Home Assistant) In log_parser.sh you need to adjust the IP address for home assistant and any parameters as required (the two lines that start with `/mnt/mmc01/mosquitto_pub`) -- a simplified `mqtt_pub` is also available for download.

-(HomeBridge, Domoticz, others) In log_parser.sh you need to replace the two lines that start with `/mnt/mmc01/mosquitto_pub` with commands that notify HomeBridge/Domoticz or your custom server of the motion detection and/or doorbell push notification. As an example you could notify HomeBridge with commands such as: 
```
/mnt/mmc01/busybox wget -O- http://10.10.10.87:8080/motion?Doorbell
```
and 
```
/mnt/mmc01/busybox wget -O- http://10.10.10.87:8080/motion?Doorbell
``` 
You obviously need to adjust the IP:PORT and the device name for HomeBridge OR adjust the whole URL for Domoticz and/or custom server accordingly so it reports the events to them. You should google how to create the device in homebridge and creat a http server to receive the notifications.

Troubleshooting -- if something is not working you can adjust the command in custom.sh to this: `/mnt/mmc01/ppsapp 2>&1 | /mnt/mmc01/log_parser.sh /mnt/mmc01/logparser.log &` -- this will create a logparser.log file in the root of the SD card with the debug log from ppsapp -- you should look for lines containing `--motion detection alarm --` or `##doorbell_push 3` which are used to trigger motion events and door bell push events. **DO NOT** leave the log enabled 100% of the time or your SD card will fill up and you'll have to copy the files back and reconfigure them.

**ALWAYS!!!** make a backup of your SD card files as ppsapp may erase the SD card when it fills up.

