1. Login to your camera using Telnet

2. Execute the following commands on your camera:
```
mkdir /etc/dropbear
ln -s /mnt/mmc01/dropbearmulti /bin/scp
/mnt/mmc01/dropbearmulti dropbearkey -t rsa -f /etc/dropbear/dropbear_rsa_host_key
/mnt/mmc01/dropbearmulti dropbear
```
3. Connect to your camera using IP + Port 22 and have fun.


You should create the key file [line 3] once instead of generating the key every boot (which would take time/memory/cpu).
If you want SSH to work at reboot/startup of the camera, you should add the above commands [apart from line 3] to custom.sh


**NOTE**

Running SSH on certain camera's might result in unexpected behavior.
The above is tested on an 8S.

Credits: https://github.com/guino/BazzDoorbell/issues/39#issuecomment-880823558
