It's fairly simple to change your doorbell sounds.
I added the following line to custom.sh, just before telnetd is started and ppsapp is restarted.

cp /mnt/mmc01/smb_pause.wav /home/sound/dingdong.wav

This will copy the file smb_pause.wav to the file that's played when someone pressed the doorbell.
But you can't take just any WAV-file, because it will sound like aliens have invaded your house.

Looking at the original doorbell WAV file, it's PCMs16 LE, mono, 8000Hz, 16 bits per sample.
![](https://user-images.githubusercontent.com/8352494/102070118-f9fc9680-3dfe-11eb-82ea-3959da1e63ca.png)

If you don't have the tools to save or convert your WAV-file, you can use this website that does it for you:
https://www.3cx.com/docs/converting-wav-file/

Enjoy!


***
Source
* https://github.com/guino/BazzDoorbell/issues/7
