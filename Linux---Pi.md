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

Enter the command sudo raspi-config. Scroll down to Boot Options and select Console Autologin. Then exit the configuration menu and reboot.

## Startup
https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/

## Splash
https://yingtongli.me/blog/2016/12/21/splash.html

config.txt
```
disable_splash=1 
```

## No pi logo
http://www.sudomod.com/forum/viewtopic.php?t=49

```
#!/bin/bash/
# Install node
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs
```



```
sudo plymouth-set-default-theme spinner
```


### Node.js start
```
sudo npm install serialport --unsafe-perm --build-from-source
```

```
var SerialPort = require("serialport");
var port = new SerialPort("/dev/tty-usbserial1", {
  baudRate: 57600
});
```
