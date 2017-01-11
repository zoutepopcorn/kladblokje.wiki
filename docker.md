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
sudo docker build .
```

REMOVE ALL IMAGES
```
sudo docker rm $(sudo docker ps -a -q)
```

ALPINE
https://github.com/yikaus/docker-alpine-bash
