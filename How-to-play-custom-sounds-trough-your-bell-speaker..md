Download/save the [play.cgi](https://github.com/guino/BazzDoorbell/blob/master/mmc/cgi-bin/play.cgi) to your SD Card and adjust the request address for your firmware which is published [here](https://github.com/guino/ppsapp-rtsp/issues/1#issuecomment-740937085).

You can play wav files from telnet/internal script by using:

`/mnt/mmc01/cgi-bin/play.cgi /home/sound/dingdong.wav`

OR by URL (assuming you have httpd installed/configured) on the format:
http://user:pass@ip/cgi-bin/play.cgi?/home/sound/dingdong.wav

[Make sure it's using the proper format: PCMs16 LE, mono, 8000Hz, 16 bits per sample]


WARNING: A path+filename longer than 127 characters can potentially crash your ppsapp, so keep that in mind and/or adjust play.cgi to check the length of the patn+filename if you have any concerns.

NOTICE: This is not a 'patch' so it should work regardless of your ppsapp being stock or patched for offline or anything else, so it should also work with whatever we come up for LED (if we get that working).


***
Source
* https://github.com/guino/BazzDoorbell/issues/10#issuecomment-748513226