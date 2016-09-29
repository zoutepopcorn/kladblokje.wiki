## adb

[install adb](http://forum.xda-developers.com/showthread.php?p=48915118#post48915118)

## create wifi connection link
adb wifi shell

adb connect 192.168.0.xxx

adb shell am start -a android.intent.action.MAIN -n com.android.settings/.wifi.WifiSettings