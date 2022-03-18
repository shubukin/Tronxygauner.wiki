# Installation des Klipper ökosystems anhand von MainsailOS
Hier beschreibe ich möglichst einfach und genau wie man ein klipper-Ökosystem anhand von MainsailOS installiert.

Es geht nur um die Installation und das Erstellen der Firmware für das Board wird gesondert abgehandelt!

## Vorbereitungen
### Hardware
an Hardware wird benötigt:
* ein RaspberryPi (egal welcher für nähere Informationen siehe (link hardware ..pi)) 
* ein USB kabel für die Verbindung Drucker<>Raspberry
* eine mikroSD-Karte (min größe muss noch recherchiert werden)
* eine Spannungsversorgung für den Raspberry (bis RaspberryPi2 kann ein 5v Netzteul verwendet werden ab dem 3er MUSS ein 5,1v Netzteil verwendet werden)
* eine SD-Karte um das Druckerboard zu flashen (wird hier nicht konkret gebraucht aber um die installation lauffahig abzuschließen
* ein SD-Karten Lese-Schreibgerät für den Rechner der auch die benötigte Sofware herunterlädt
* ein Netzwerkkabel für RaspberryPI 1-2 und ab raspberry 3 kann alternativ auch wlan verwendet werden. Ansonsten wird auch bei RaspberryPi 3b(+) und 4 auch ein LAN-Kabel benötigt.
### Software
siehe bitte [Softwareempfehlungen](https://github.com/shubukin/Tronxygauner/wiki/Softwareempfehlungen) 

Notwendig:

* browser deiner Wahl
* balena etcher
* sd formatter
* notepad++ oder anderer Editor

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

## Optional: WLAN
Die frisch bechriebene SD-Karte sollte nun eine Partition Names `boot` haben in dieser liegt eine Datei `mainsailos-wpa-supplicant.txt` hier wird 
```
## WPA/WPA2 secured
#network={
#  ssid="put SSID here"
#  psk="put password here"
#}
```
 in 
```
## WPA/WPA2 secured
network={`
  ssid="hier den WLAN Namen eintragen"`
  psk="hier das Passwort"`
}
```

geändert. Dann die Datei speichern und die SD-Karte auswerfen.

## Erster boot des raspberry
### Zusammenbau und erster Systemstart
1. zuerst wird die aus dem abschnitt Flashen des Image in den raspberry gestecken
2. wird das LAN-Kabel in den raspberry und auf der anderen seite in ein Switch/Router gesteckt
3. nun wird das netzteil in die steckdose und in den raspberry gesteckt, es sollten nun eine grüne LED (Power) leuchten und eine weitere sollte anfangen zu blinken
### Auffinden des Raspberry und Erstkontakt
#### Windows
In das Sucheingabefeld neben dem Windows-Button klicken ![Windows Stratbutton](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/anleitung%20windowsbutton.png) hier `cmd` eintippen und mit Eingabetaste bestätigen. 

Nun öffnet sich ein Terminal-Fenster:
![Windows Terminal leer](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/windows_terminal_leer.png)

In dieses Terminal wird nun `ipconfig` eingegeben und mit der Eingabetaste bestätigt. 

Die ausgabe sollte in etwa so aussehen:
![Windows Terminal ipconfig](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/windows_terminal_ipconfig.png)

Hier ist nun die Ausgabe der IP-Adresse interessant wie auch die Subnetzmaske.
Die IP-Adresse gibt die adresse des eigenen rechners an und in verbindung mit der netzwerkmaske wird das komplette netzwerkdefiniert also wie groß der IP-Bereich ist die Netzwerkadresse wie auch den Broadcast.

IP-Adresse:

![ipconfig IP-Adresse](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/windows_terminal_ipconfig_ipdresse.png)

Subnetmaske:

![ipconfig Subnetzmaske](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/windows_terminal_ipconfig_subnetzmaske.png) 

Diese gewonnenen informationen werden jetzt einfach in den Heise Netzwerkrechner eingtragen und schon sind Netadresse CIDR-Suffix bekannt

[Externer Link zum Heise Netzwerkrechner](https://www.heise.de/netze/tools/netzwerkrechner/)

Die Ausgabe vom Netzwerkrechner:

![Netzwerkrechner](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/heise%20Netzwerkrechner.png)

**Dies sind recht wichtige informationen also lohnt sich ein notieren!**

Nun wird zenmap geoffnet und unter `Ziel:` wird `Netzwerkadresse/CIDR-Suffix` eingegeben und unter `profil:` wird `Ping Scan` ausgewählt.

![zenmap Eingabe](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/nmap_eingabe.png)

jetzt den `Scan`Button klicken und schon wird das komplette Netzwerk nach Netzwerkgeräten gescannt. Uns interessiert nur der/die raspberry einträge/ergebnisse

Das ergebnis sollte so ähnlich aussehen:

![nmap Ausgabe](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/nmap_ausgabe_markiert.png)

Wenn schon RaspberryPi im Netzwerk schon vorhanden sind, am besten einmal scannen bevor man den Mainsail/klipper RaspberryPi mit strom versorgt und dann nochmal mitgestarteten so erkennt man welcher hinzugekommen ist.

Nun ist die Ip-Adresse wie auch der Name (falls vorhanden). in dem Beispiel ist `172.16.79.107` die IP-Adresse und `superracer.felge.lan` der Name des RaspberryPi.

Jetzt einen Browser öffnen und in der Addresszeile `http://172.16.79.107` eingeben und mit der Eingabetaste bestätigen (Alternativ geht auch `http://superracer.felge.lan`)

![Adresse](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/Addresszeile_browser.png)

Jetzt sollte Mainsail mit Fehlermeldung zu sehen sein:

![Mainsail](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/mainsail_first.png)

Damit ist dieser Abschnitt erfolgreich abgeschlossen.

## Firmware bauen und druckerboard flashen
### Per ssh eine Terminalverbindung aufbauen
#### Windows

In das Sucheingabefeld neben dem Windows-Button klicken ![Windows Stratbutton](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/anleitung%20windowsbutton.png) hier `putty` eintippen und mit Eingabetaste bestätigen.

![putty](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/putty.png)

Hier nun unter `Host Name (or IP address)` die bekannte IP-Adresse eingeben und auf `Open` klicken.

Jetzt öffnet sich ein Terminal-Fenster und es wird nach einem Benutzernamen gefragt, hier `pi` eingeben und mit der Eingabetaste bestätigen.

![putty username](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/putty_login_username.png)

Nun Wird nach einem Passwort gefragt, welches `raspberry` lautet auch dieses wird mit der Eingabetaste bestätigt.

![putty passwort](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/putty_login_passwort.png)

Jetzt erscheint eine Willkomens Nachricht mit einem Prompt gefolgt:

![putty prompt](https://github.com/shubukin/Tronxygauner/blob/main/wiki%20stuff/images/putty_login_bash.png)

Nun `passwd` eingeben und mit Eingabetaste bestätigen. nun das aktuelle Passwort `raspberry`eingeben nach erneuter Eingabentasten bestätigung wird nun nach dem neuen passwort gefragt einfach eines nach belieben vergeben.

Damit ist dieser Abschnitt erfolgreich abgeschlossen.

### Firmware bauen

Im terminal `cd klipper`eingeben (Tipp: mit Tab kann man in der Konsole vervollständigen, `cd k` + `Tab` wird zu `cd klipp` vervollständigt, noch `e` + `Tab` ergibbt `cd klipper`)











#### Linux
in einem Terminal ifconfig oder ip a eingeben und nach der ip der netzwerkschnitstelle (eth0) schauen
1. Am Rechner zenmap öffnen 

