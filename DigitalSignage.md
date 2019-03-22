Das Digital Signage auf dem RasberryPI nutzt die [Screenly Open Source Edition](https://www.screenly.io/ose/)

Installiert ist das [Image der Version 0.16](https://github.com/Screenly/screenly-ose/releases/tag/0.16) 

Folgende Änderungen wurden vorgenommen. 

* Nach dem ersten Starten des Systems über die Tastatur auf einen Loginscreen wechseln und anmelden. Nach dem Anmelden mit `sudo raspi-config` auf dem System den SSH Dämon aktivieren.

* Per Default greift sich das System eine IP per DHCP. Darum in der Datei `/etc/network/interfaces` folgende Eintragungen machen


```
# das loopback-Interface
auto lo
iface lo inet loopback
    
auto eth0
iface eth0 inet static
address 192.168.101.20
netmask 255.255.255.0
broadcast 192.168.101.255
network 192.168.101.0
gateway 192.168.101.1
    
```

* In der Datei `/boot/config.txt` folgende Einträge aktivieren bzw ändern. Details können unter [https://www.raspberrypi.org/documentation/configuration/config-txt/video.md](https://www.raspberrypi.org/documentation/configuration/config-txt/video.md) nachgelesen werden.

```
disable_overscan=1 # ist normalerweise deaktiviert

hdmi_group=1   # 1080p29,97 auf dem HDMI Ausgang
hdmi_mode=34   # erzwingen

```

Nach dem Neustart nutzt das System nun den gesamten Bildschirm und durch das erzwingen des Videomodus wird das Signal nun auch vom Videomischer erkannt, ohne einen zusätzlichen Signalkonverter dazwischen zu schalten.

Mit einem Browser kann nun die Bedienoberfläche unter der der Adresse http://192.168.101.20 aufgerufen werden.

![](https://raw.githubusercontent.com/wptv-tools/Videoset-Ada/master/Wiki%20Assets/screenly-screenshot.png)

Zu jedem Screen kann angegeben werden innerhalb welches Zeitraums er ausgegeben wird. So ist es auch möglich Uhrzeitabhängige Folien zu verwenden, z.b.  mit Hinweisen auf die nächste Session, das Mittagessen usw.