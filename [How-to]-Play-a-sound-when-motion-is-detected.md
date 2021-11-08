1. Upload the sound you want to the root folder of your camera.

[Make sure it's using the proper format: PCMs16 LE, mono, 8000Hz, 16 bits per sample]

2. Download the correct ppsapp file from: https://github.com/guino/ppsapp-rtsp/issues/1 and upload the file to the root folder of your camera.

3. Create a file called log_parser.sh [in root directory] and add the following.

```
#!/bin/sh

# contains(string, substring)
#
# Returns 0 if the specified string contains the specified substring,
# otherwise returns 1.
contains() {
    string="$1"
    substring="$2"
    if test "${string#*$substring}" != "$string"
    then
        return 0    # $substring is in $string
    else
        return 1    # $substring is not in $string
    fi
}

main() {
    IFS='$\n'
    while true; do
        read -r BUF;
        if [ $? -ne 0 ]; then
            sleep 1;
            continue
        fi
        if contains "$BUF" "--motion detection alarm --"; then
            /mnt/mmc01/busybox wget -O- http://10.10.10.87:8080/motion?Doorbell
        elif contains "$BUF" "##doorbell_push 3"; then
            /mnt/mmc01/busybox wget -O- http://10.10.10.87:8080/doorbell?Doorbell
        fi
    done
}

main
```

4. Replace `/mnt/mmc01/busybox wget -O- http://10.10.10.87:8080/motion?Doorbell` with `/mnt/mmc01/cgi-bin/play.cgi /mnt/mmc01/yoursound.wav`

5. Edit your custom.sh and include `/mnt/mmc01/ppsapp 2>&1 | /mnt/mmc01/log_parser.sh &` (replacing `/mnt/mmc01/ppsapp &`) after `kill $PPSID`

6. Reboot camera and have fun!



***
Sources

* https://github.com/guino/BazzDoorbell/issues/23
* https://github.com/guino/BazzDoorbell/issues/10#issuecomment-887617960
