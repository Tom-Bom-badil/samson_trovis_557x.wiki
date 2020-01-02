# Grundeinrichtung von smartHomeNG

Bitte hab Verständnis dafür, dass hier nicht weiter auf Installation, Konfiguration und Inbetriebnahme des Grundsystems eingegangen wird. Es wird hier vorausgesetzt, dass SmartHomeNG fertig installiert und konfiguriert ist. Individuellen Support gibt die Community [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py) sowie die Anwenderdoku auf der [Webseite von smartHomeNG](https://www.smarthomeng.de/).

_Tip: Wer es einfach haben möchte, nimmt das fertige [Raspi-Image von Onkelandi](https://knx-user-forum.de/forum/supportforen/smarthome-py/1365319-smarthomeng-1-6-image-f%C3%BCr-raspberry-pi). Damit lässt sich ein laufendes System samt Visu und allen Plugins in kürzester Zeit aufsetzen._

# Kopieren des Plugins

~~(Dieser Schritt ist nur solange notwendig, bis das Plugin in die offizielle shNG Plugin-Sammlung aufgenommen wurde. Es empfiehlt sich, für das Kopieren Samba auf dem shNG-System einzurichten, da dann einfaches Copy-Paste im Windows Explorer möglich ist - siehe [hier](https://www.smarthomeng.de/user/installation/komplettanleitung_samba.html)).~~

~~Dieses Git als .zip herunterladen und entpacken. Anschließend im Plugin-Pfad von shNG (üblicherweise /usr/local/smarthome/plugins) ein Verzeichnis 'Trovis557x' erstellen und alle Dateien des Gits dorthin kopieren.~~

Das Plugin ist mittlerweile fester Bestandteil des shNG Plugin-Repos, wird also automatisch mit allen anderen shNG-Plugins installiert.

Nur die Datei `<plugin-Verzeichnis>/shNG-items/trovis.yaml` muss noch von Hand in das Verzeichnis `/usr/local/smarthome/items` kopiert werden.

# Installation der benötigten Module

Als Module werden serial und modbus benötigt:  
`sudo pip3 install pyserial pymodbus` 

# Konfiguration des Plugins

Die Informationen aus folgenden beiden Dateien kopieren:
- `<plugin-Verzeichnis>/shNG-etc/plugin.yaml`: Diese Einträge MÜSSEN zu `/usr/local/smarthome/etc/plugin.yaml` hinzugefügt werden.
- `<plugin-Verzeichnis>/shNG-etc/logging.yaml`: Diese Einträge KÖNNEN zu `/usr/local/smarthome/etc/logging.yaml` hinzugefügt werden, wenn debug-Logging gewünscht ist. Achtung - es können dann große Logfiles unter /usr/local/smarthome/var/log entstehen!

Sollen Einstellungen wir Port, Baudrate oder Abfrageintervall geändert werden, so erfolgt dies im Abschnitt `Parameters` in der `plugin.yaml` im Plugin-Verzeichnis.

# Items hinzufügen oder entfernen

Die Datei `/usr/local/smarthome/items/trovis.yaml` enthält alle Item-Definitionen und kann jederzeit erweitert oder gekürzt werden. In der Datei `plugin.yaml` im Plugin-Verzeichnis ist eine detaillierte Beschreibung aller Itemattribute zu finden.

# Neustart

Bitte am Ende den Neustart von shNG nicht vergessen: `sudo service smarthome restart`  

Das Backend und das Admin-Interface sollten jetzt einen Abschnitt "heizung" mit den Trovis-Items enthalten, welche alle 60s (Standard) mit Daten befüllt werden.

![111](https://user-images.githubusercontent.com/20954551/62578535-ac365c80-b8a1-11e9-8445-83848b065107.png)