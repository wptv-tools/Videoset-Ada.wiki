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

* In der Datei `/boot/config.txt` folgende Einträge aktivieren bzw ändern

```
disable_overscan=1 # ist normalerweise deaktiviert

hdmi_group=1   # 1080p29,97 auf dem HDMI Ausgang
hdmi_mode=34   # erzwingen

```