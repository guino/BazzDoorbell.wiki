Yes, there're two ways to make the device work offline (disconnected from the tuya servers).

Option 1 (Preferred):

Just use the information in this link:
https://github.com/guino/ppsapp-rtsp/issues/21#issuecomment-918777873

Option 2 (extra patching):

If you plan to use the device on an isolated network (no internet access at all), the only option to allow the device to boot completely (and enable RTSP/ONVIF) is by patching ppsapp to not 'wait' for a connection to the tuya server during boot. Some firmware versions have an 'offline' patch available and there are instructions on how to build an offline patch buried in https://github.com/guino/BazzDoorbell/issues/4 -- if you have a firmware without an offline patch and need to use the device on an isolated network feel free to request an offline patch for it but I would like to avoid making offline patches in general as it takes extra time for me to create them. Also keep in mind that if you'd like the date/time to be correct you will also need to create an NTP server within the isolated network (and add a command to custom.sh to start the NTP client) so that the device displays the correct date/time in the video feed.

I understand that many people have concerns with keeping open connections to tuya servers as a potential security risk and this is why I am providing this information -- I do believe 'Option 1' is enough to limit the risks/exposure considerably. Personally I still leave my devices connected to the internet (100% of the time) because I like to use the phone app, but I also have placed my devices in a 'guest' network with internet access and no actual access to the computers on my network, so you should decide how you deal with security on your network.