I found a great source of inspiration in the wiki here
https://github.com/ttn-zh/ic880a-gateway/wiki
and built my own LoRaWAN gateway based on the IMST iC880a board for The Things Network.

![](https://github.com/salekd/TTNgateway/blob/master/gateway.JPG)
![](https://github.com/salekd/TTNgateway/blob/master/gateway2.JPG)

Link to my TTN gateway console: https://console.thethingsnetwork.org/gateways/eui-b827ebfffe8bd241

I had an issue with the gateway freezing often. Apparently, this was related to having the WiFi and Bluetooth on. Restarting the gateway regularly with a cron job also helps. For more information from other users, see the discussion here
https://www.thethingsnetwork.org/forum/t/imst-ic880a-rpi-gateway-hangs-every-few-weeks/2027



### Internet connection

Configure the ethernet connection with DHCP in `/etc/network/interfaces`

```
auto lo eth0
iface lo inet loopback
iface eth0 inet dhcp
```

Disable WiFi and Bluetooth using Device Tree overlays https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README
Add the following lines in `/boot/config.txt`

```
dtoverlay=pi3-disable-wifi
dtoverlay=pi3-disable-bt
```


### Automatic reboot

Run `sudo crontab -e` and add the following line to restart every day at 4am.

```
0 4 * * * shutdown -r now
```



### Links

* https://wireless-solutions.de/products/long-range-radio/ic880a
* https://www.thethingsnetwork.org/forum/uploads/default/original/1X/4fbda86583605f4aa24dcedaab874ca5a1572825.pdf
* LoRa crash course by Thomas Telkamp: https://www.youtube.com/watch?v=T3dGLqZrjIQ