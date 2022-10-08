# Unstable!!!! nicht folgen!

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
3. einen Datei-brower öffnen eine neue textdatei anlegen als namen `ssh.` eingeben, eine weiter neue textdatei anlegen mit dem Namen `userconf.txt` in diese nun  `pi:$/4.VdYgDm7RJ0qM1$FwXCeQgDKkqrOU3RIRuDSKpauAbBvP11msq9X58c8Que2l1Dwq3vdJMgiZlQSbEXGaY5esVHGBNbCxKLVNqZW1` einfügen und speichern.
4. SD-Karte auswerfen 