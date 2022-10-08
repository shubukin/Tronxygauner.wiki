# Installation von Klipper per raspbian und kiauh
## Benötigtes material:
* Raspberry pi
* SD-Karten Lese- Schreibgerät
* 2 SD-Karten, eine größer 4gb
* Netzwerkkabel zum Router/Switch (entfällt bei wlan)
* Netzteil für den Raspberry 

## SD Karte vorbereiten
1. Betriebssystem herunterladen [Raspberry Pi OS Lite 32-bit ](https://downloads.raspberrypi.org/raspios_lite_armhf/images/raspios_lite_armhf-2022-09-26/2022-09-22-raspios-bullseye-armhf-lite.img.xz) kann man für alle Raspberrys nutzen oder [Raspberry Pi OS Lite 64-bit](https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26/2022-09-22-raspios-bullseye-arm64-lite.img.xz) nur für Raspberry 3B 3B+ 3A+ 4 400 Zero 2 W nutzen!
2. balenaEtcher herrunterladen und installieren per [balenaEtcher Download-Seite](https://www.balena.io/etcher/) und installieren. dann die sd karte per kartenleser an den pc stecken und balenaEtcher als Administrator öffnen. Nun das eben heruntergeladene Rasberry Pi OS Image als Quelle wählen, als Ziel die SD-Karte wählen und auf flash klicken. Nach success sollte sich ein Laufwerk `boot` im system finden lassen.
3. einen Datei-brower öffnen eine neue textdatei anlegen als namen `ssh.` eingeben, eine weiter neue textdatei anlegen mit dem Namen `userconf.txt` in diese nun  `pi:$6$c70VpvPsVNCG0YR5$l5vWWLsLko9Kj65gcQ8qvMkuOoRkEagI90qi3F/Y7rm8eNYZHW8CY6BOIKwMH7a3YYzZYL90zf304cAHLFaZE0` einfügen und speichern.
4. SD-Karte auswerfen 

## 1. Boot und Netzwerk auf systemd umstellen
warum?  In zukünftigen Raspbian-Versionen wird "systemd" die Netzwerk-Konfiguration übernehmen. und ich finde es sauberer 
* Die vorbereitete SD-Karte in den Raspberry stecken. und abwarten es wird das Dateisystem auf die größe der SD angepasst. ssh-key wird berechnet usw. dann startet der raspberry neu. 
* per SSH auf den raspberry verbinden (wie man den raspberry findet sollte bekannt sein, eigener artikel könnte folgen) `raspberry login: pi` `Password: raspberry` 
* system per `sudo apt update` und `sudo apt upgrade` updaten
* per `systemctl status systemd-networkd` überprüfen ob der Dienst "systemd-networkd" vorhanden ist. als Ergebnis sollte `Loaded: loaded` zu sehen sein.
*  Alle Netzwerdienste abschalten:   
`sudo update-rc.d networking remove` `sudo systemctl stop dhcpcd` `sudo systemctl disable dhcpcd`
* systemd-resolved aktivieren und starten (Namensauflösung):
`sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf`   
`sudo systemctl enable systemd-resolved` 
 `sudo systemctl start systemd-resolved` `sudo systemctl enable systemd-resolved`
* Status prüfen `sudo systemctl status systemd-resolved` In der Zeile `Loaded: loaded` sollte hinten `enabled` stehen.
* sudo `nano /etc/systemd/network/eth0.network` 

**Statisch:**

[Match]

Name=eth0


[Network]

Address=192.168.1.2/24

Gateway=192.168.1.1

DNS=192.168.1.1


**DHCP:**

[Match]

Name=eth0

[Network]

DHCP=yes
* systemd-networkd aktivieren, starten: `sudo systemctl enable systemd-networkd`
`sudo reboot`
## bissel eyecandy ... neofetch installieren 
* `sudo apt install neofetch`
* `sudo nano /etc/update-motd.d/01-neofetch` mit folgenden inhalt füllen: `#!/bin/sh

/usr/bin/neofetch --disable title --config none
`



