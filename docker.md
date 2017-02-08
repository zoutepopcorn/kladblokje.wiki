```
docker exec -u 0 -it mycontainer bash
```

TODO in the docker

**Usb**
```
docker run -t -i --device=/dev/ttyUSB0 ubuntu bash
```

**Variable**
```
export ESP_ROOT=/home/esp/esp-open-sdk
```

```
apt-get install libusb-1.0-0-dev
```

**Build from Dockerfile **
```
sudo docker build -t naam .
```

REMOVE ALL IMAGES
```
sudo docker rm $(sudo docker ps -a -q)
```

ALPINE
https://github.com/yikaus/docker-alpine-bash


```
PI
```
docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock hypriot/rpi-dockerui


```
sudo docker -d -p 9000:9000 run portainer/portainer:arm
```

**RUN ON BOOT?***
```
sudo docker run --restart=always -d esp32ide
```




