On:

```
cd /etc/network/interfaces.d
```
Where X is the USBL identification (254 for RX and 253 for TX)

### eth0-0 file:



```
auto eth0:0
iface eth0:0 inet static
    address 192.168.1.X
    netmask 255.255.255.0
    gateway 192.168.1.131
```

### eth0-1 file:

```
auto eth0:1
iface eth0:1 inet static
    address 192.168.0.X
    netmask 255.255.255.0
    gateway 192.168.1.131
```

### eth0-dhcp file:

Must remain commented

```
## Uncomment this if you want to use dhcp to have access to the internet
# auto eth0:dhcp
# iface eth0:dhcp inet dhcp
```

### lo file:

```
auto lo
iface lo inet loopback

```
