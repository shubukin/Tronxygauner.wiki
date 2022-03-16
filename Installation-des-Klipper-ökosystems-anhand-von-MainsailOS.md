# Installation des Klipper ökosystems anhand von MainsailOS
Hier beschreibe ich möglichst einfach und genau wie man ein klipper-Ökosystem anhand von MainsailOS installiert.

Es geht nur um die Installation und das Erstellen der Firmware für das Board wird gesondert abgehandelt!

## Vorbereitungen
### Hardware
an Hardware wird benötigt
* ein Raspberry pi (egal welcher die alten/kleinen haben nur nicht genug power für hd livestream usw) 
* ein usb kabel für die Verbindung Drucker<>Raspberry
* eine sd karte (min größe muss noch recherchiert werden)
* eine Spannungsversorgung für den Raspberry 
* eine sd karte um das Druckerboard zu flashen (wird hier nicht konkret gebraucht aber um die installation lauffahig abzuschließen
* ein sd karten lese-schreibgerät für den pc der auch die benötigte sofware herunterlädt
* ein netzwerkkabel für mindestens raspberry 1-2 und ab raspberry 3 kann auch wlan verwendet werden ansonsten wird auch hier ein lan-Kabel benötigt.
### Software
Notwendig:

* browser deiner Wahl
* balena etcher
* sd formatter

Vorteilhaft:
* putty
* winscp /Cyberduck

Download:
* MainsaiOS [Download MainsailOS](https://github.com/mainsail-crew/MainsailOS/releases)

## Flashen des Image
1. Zuerst legen wir die sd karte für den raspberry in den sd-reder/writer des Rechners.
2. nun öffnen wir den sd formatter und formatieren die sd karte, titel/name ist egal.
3. balenaEtcher öffnen dann "Flash from file" auswählen zur herruntergeladenen mainsailos.zip navigieren und diese auswählen. Bei "Select target" die frisch formatierte sd auswählen und dann auf "Flash!" klicken. 
4. nun wird das image geschrieben und auch die geschriebenen daten überprüft. "Flash Complete!" sollte ein erstes kleines erfolgserlebnis beschehren, denn nun ist das image schon auf der sd karte und es geht zum nächten Schritt 

## Erster boot des raspberry
### Zusammenbau und 1. Systemstart
1. zuerst wird die aus dem abschnitt Flashen des Image in den raspberry gestecken
2. wird das LAN-Kabel in den raspberry und auf der anderen seite in ein Switch/Router gesteckt
3. nun wird das netzteil in die steckdose und in den raspberry gesteckt, es sollten nun eine grüne LED (Power) leuchten und eine weitere sollte anfangen zu blinken
### Auffinden des Raspberry und Erstkontakt
1. Am Rechner zenmap öffnen 

