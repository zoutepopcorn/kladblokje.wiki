.


Configuring an interface to use DHCP (client), just put this in your /etc/network/interfaces:
```
auto eth0
iface eth0 inet dhcp
```

```
ifdown eth0
ifup eth0
```

