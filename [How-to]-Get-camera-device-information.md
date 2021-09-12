The simplest way to get information from the camera/device is to use existing URLs, this is done with the following format:

http://admin:056565099@IP/URL   (i.e. http://admin:056565099@192.168.0.123/devices/deviceinfo )

NOTE1: The admin:056565099 is the user:password to login into the camera/device -- depending on the web browser used you may get a user and password prompt in which case you should enter user: admin, password: 056565099

NOTE2: Some versions of firmware require using ppsFactoryTool.txt to enable the URLs. Some versions firmware have the URLs on port 8090. If the URLs are not working with the format above, try creating ppsFactoryTool.txt (see 
https://github.com/guino/BazzDoorbell/wiki/%5BHow-to%5D-Change-WiFi-without-the-need-to-reset-and-reflash-the-camera for how) and then try port 8090 (i.e. http://admin:056565099@192.168.0.123:8090/devices/deviceinfo )

There's a nice list of useful URLs on the issue below:

https://github.com/guino/BazzDoorbell/issues/49

Other than URLs the only other way of getting information from the camera is to open the device. After opening the device you get information by reading labels and/or using a UART adapter (TTL 3.3v) or using a flash programmer to read the flash. In most cases using a flash programmer requires removing the flash chip from the board with a heat gun. I have had success with reading/writing the flash by disconnecting pin 6 from the chip but it is very easy to damage the board/chip doing this so unless you're very skilled or are willing to brick the device I would not recommend it.