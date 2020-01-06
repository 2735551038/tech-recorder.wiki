/etc/network/interfaces
```
iface enp0s3 inet static
address 192.168.31.99
netmask 255.255.255.0
gateway 192.168.3.1

```
/etc/resolvconf/resolv.conf.d/base
```
nameserver 192.168.3.1 #dns
```

```
resolvconf -u
/etc/init.d/networking restart
```

