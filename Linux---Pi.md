ip 
```
hostname -I
```

## Startup

No logo startup: to /boot/cmdline.txt
```
logo.nologo 
```

## Chromium
```
#!/bin/bash
SIZE="$(cat ca | awk '$1 == "geometry" { print $2","$3 }')"
CMD="chromium-browser --window-size=$SIZE http://nu.nl --start-fullscreen --kiosk"
echo "$CMD"
$CMD
```


## Startup
```

```


## Autologin

 /etc/lightdm/lightdm.conf 

```
autologin-user=pi
```

https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/