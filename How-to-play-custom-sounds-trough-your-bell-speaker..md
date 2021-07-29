Download/save the play.cgi to your SD Card and adjust the request address for your firmware which I published here.

You can play wav files from telnet/internal script by using:

`/mnt/mmc01/cgi-bin/play.cgi /home/sound/dingdong.wav`

OR by URL (assuming you have httpd installed/configured) on the format:
http://user:pass@ip/cgi-bin/play.cgi?/home/sound/dingdong.wav

I highly recommend you check and use the exact .wav file format (bitrate, channels etc) of the existing files as I have no idea if different formats would work or cause any problem (I only tried the existing ones).

WARNING: A path+filename longer than 127 characters can potentially crash your ppsapp, so keep that in mind and/or adjust play.cgi to check the length of the patn+filename if you have any concerns.

NOTICE: This is not a 'patch' so it should work regardless of your ppsapp being stock or patched for offline or anything else, so it should also work with whatever we come up for LED (if we get that working).


***
Source
* https://github.com/guino/BazzDoorbell/issues/10#issuecomment-748513226