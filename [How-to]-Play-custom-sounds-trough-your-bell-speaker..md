Download/save the [play.cgi](https://github.com/guino/BazzDoorbell/blob/master/mmc/cgi-bin/play.cgi) to your SD Card and adjust the request address for your firmware which is published [here](https://github.com/guino/ppsapp-rtsp/issues/1#issuecomment-740937085).

You can play wav files from telnet/internal script by using:

`/mnt/mmc01/cgi-bin/play.cgi /home/sound/dingdong.wav`

OR by URL (assuming you have httpd installed/configured) on the format:
http://user:pass@ip/cgi-bin/play.cgi?/home/sound/dingdong.wav

[Make sure it's using the proper format: PCMs16 LE, mono, 8000Hz, 16 bits per sample]


WARNING: A path+filename longer than 127 characters can potentially crash your ppsapp, so keep that in mind and/or adjust play.cgi to check the length of the patn+filename if you have any concerns.

NOTICE: This is not a 'patch' so it should work regardless of your ppsapp being stock or patched for offline or anything else, so it should also work with whatever we come up for LED (if we get that working).

For the technically inclined: It is likely possible to make a fifo and use nc+cgi (from busybox) to receive an audio "stream" being recorded on a computer and pushed into the fifo which has been passed as play.cgi parameter for playback. I have never tried it and I don't see anything in the tuya code that would prevent it from working (it seems to read the file passed for playback until it runs out of data, but it would probably need the right headers to work). Due to the slow wifi on these devices there would likely be a lag but it is something that someone with a lot of time in their hands could try.

***
Sources
* https://github.com/guino/BazzDoorbell/issues/10#issuecomment-748513226
* https://github.com/guino/BazzDoorbell/issues/4#issuecomment-797873986