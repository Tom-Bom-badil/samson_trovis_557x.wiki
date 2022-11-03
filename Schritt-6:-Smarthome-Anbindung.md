> Exemplarisch für andere Systeme soll hier die Anbindung an smarthomeNG und smartVISU gezeigt werden,<br/>denn hierfür wurde dieses Git ursprünglich erstellt.

# smarthomeNG

## Grundeinrichtung von smartHomeNG

Bitte hab Verständnis dafür, dass hier nicht weiter auf Installation, Konfiguration und Inbetriebnahme des Grundsystems eingegangen wird. Es wird hier vorausgesetzt, dass SmartHomeNG fertig installiert und konfiguriert ist. Individuellen Support gibt die Community [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py) sowie die Anwenderdoku auf der [Webseite von smartHomeNG](https://www.smarthomeng.de/).

_Tip: Wer es einfach haben möchte, nimmt das fertige [Raspi-Image von Onkelandi](https://knx-user-forum.de/forum/supportforen/smarthome-py/1365319-smarthomeng-1-6-image-f%C3%BCr-raspberry-pi). Damit lässt sich ein laufendes System samt Visu und allen Plugins in kürzester Zeit aufsetzen._

## Kopieren des Plugins

(Durchstreichungen entfallen ab 11-2019)

~~(Dieser Schritt ist nur solange notwendig, bis das Plugin in die offizielle shNG Plugin-Sammlung aufgenommen wurde. Es empfiehlt sich, für das Kopieren Samba auf dem shNG-System einzurichten, da dann einfaches Copy-Paste im Windows Explorer möglich ist - siehe [hier](https://www.smarthomeng.de/user/installation/komplettanleitung_samba.html)).~~

~~Dieses Git als .zip herunterladen und entpacken. Anschließend im Plugin-Pfad von shNG (üblicherweise /usr/local/smarthome/plugins) ein Verzeichnis 'Trovis557x' erstellen und alle Dateien des Gits dorthin kopieren.~~

Das Plugin ist mittlerweile fester Bestandteil des shNG Plugin-Repos, wird also automatisch mit allen anderen shNG-Plugins installiert.

Nur die Datei `<plugin-Verzeichnis>/shNG-items/trovis.yaml` muss noch von Hand in das Verzeichnis `/usr/local/smarthome/items` kopiert werden. Plugin-Verzeichnis (Standard): `/usr/local/smarthome/plugins/trovis_557x`.

## Installation von notwendigen Python-Modulen

Das Plugin verwendet serial und modbus. Installation in der Kommandozeile:  `sudo pip3 install pyserial pymodbus`.

## Konfiguration des Plugins

Die Inhalte der beiden folgenden Dateien aus dem Plugin-Verzeichnis (Standard: `/usr/local/smarthome/plugins/trovis_557x`) wie folgt kopieren:
- `<plugin-Verzeichnis>/shNG-etc/plugin.yaml`: Diese Einträge **MÜSSEN** zu `/usr/local/smarthome/etc/plugin.yaml` hinzugefügt werden, sonst kann shNG das Plugin nicht ordnungsgemäß laden, weil wichtige Angaben fehlen.
- `<plugin-Verzeichnis>/shNG-etc/logging.yaml`: Diese Einträge **KÖNNEN** zu `/usr/local/smarthome/etc/logging.yaml` hinzugefügt werden, wenn erweitertes Debug-Logging gewünscht ist. Achtung - es können dann große Logfiles unter /usr/local/smarthome/var/log entstehen!

Sollen Einstellungen wir Port, Baudrate oder Abfrageintervall geändert werden, so erfolgt dies im Abschnitt `Parameters` in der `plugin.yaml` im Plugin-Verzeichnis.

## Items (Register, Coils) hinzufügen oder entfernen

Die Datei `/usr/local/smarthome/items/trovis.yaml` enthält alle Item-Definitionen und kann jederzeit erweitert oder gekürzt werden. In der Datei `plugin.yaml` im Plugin-Verzeichnis ist eine detaillierte Beschreibung aller Itemattribute zu finden.

## Neustart

Bitte am Ende den Neustart von shNG nicht vergessen: `sudo service smarthome restart`  

Das Backend und das Admin-Interface sollten jetzt einen Abschnitt "heizung" mit den Trovis-Items enthalten, welche alle 60s (Standard) mit Daten befüllt werden.

![111](https://user-images.githubusercontent.com/20954551/62578535-ac365c80-b8a1-11e9-8445-83848b065107.png)

# smartVISU

Derzeit werden die Elemente der Browserseite noch einzeln und nicht als ein kombiniertes Widget in den HTML-Code eingefügt. Die verwendeten Bilder sind ein einem [separaten Git Repo](https://github.com/Tom-Bom-badil/sv-simple-layout/tree/main/Rene/pics/heizung) zu finden (abfotografiert und selbst nachgezeichnet, können daher gern weiterverwendet werden).

Auf den folgenden Beispielseiten wird z.B. folgendes angezeigt (alle Bildschirmelemente sind interaktiv):

**Links:**
* Umschaltbare svg's mit Hydraulikschema und farbiger Kennzeichnung des aktuellen Betriebszustands (Aus, Heizung, Warmwasser); darauf die aktuellen Messwerte aus dem Regler; klick=vergrößerte Ansicht mit zusätzlichen Beschriftungen.
* In 'Plain HTML/CSS' gezeichneter Regler mit svg's für die Bedienknöpfe; im Display als HTML-Tabelle die Betriebsdaten; Klick=Plot mit Wochenansicht der gemessenen Temperaturen.
* Unter dem Display ist auf der freien Fläche noch ein Plot mit der aktuell eingestellten Heizkurve inkl. möglicher Begrenzungswerte geplant (VLmin, VLmax).

**Rechts:**
* Verschiedene Plots mit historischen Betriebswerten (Standardansicht=jeweils 2 Tage, Klick=Popup mit 7-Tages-Ansicht). Alle historischen Daten kommen aus einer MariaDB (MySQL) Datenbank, die von shNG beschrieben wird.

Die Anfänge, gezeigt wird Umschaltung Heiz- und WW-Betrieb:

![Beispiel1](https://user-images.githubusercontent.com/20954551/71661699-5336fb80-2d4f-11ea-9153-201dc349fa5d.png)

![Beispiel2](https://user-images.githubusercontent.com/20954551/71663900-3d2d3900-2d57-11ea-8353-309e2d9fb924.png)

Weiterentwickelte Form, Stand heute:

![Beispiel3](https://user-images.githubusercontent.com/20954551/196255234-71de8463-4bf9-4b84-9c23-816d685632e4.png)
