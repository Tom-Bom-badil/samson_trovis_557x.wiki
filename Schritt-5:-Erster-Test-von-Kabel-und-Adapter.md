:fire: **Update / Achtung:** Diese Anleitung bezieht sich auf die Verwendung von ModbusRTU gemäß dieser Anleitung. Bei Verwendung von alternativen Adaptern wie dem K7 oder dem E2 per ModbusTCP sind ggf. andere Einstellungen zu verwenden (siehe Beschreibung zu alternativen Adaptern am Ende dieser Bauanleitung).

# Windows mit Trovis View (USB-Version)

Ein guter Test, ob Kabel und Adapter funktionieren, ist unter Windows das kostenlose [Trovis-View](https://www.samson.de/de/service-support/downloads/trovis-view/) des Reglerherstellers.

Nach der Installation und dem ersten Aufruf von Trovis-View bitte den richtigen Regler und die korrekte Firmware-Version auswählen (notfalls 1x Regler stromlos machen (Sicherung raus und wieder rein - beim Hochfahren zeigt der Regler die Firmware-Version an, z.B. '2.21'):

![3](https://user-images.githubusercontent.com/20954551/62521944-eddaef00-b830-11e9-95a4-02b26e574406.png)

Dann sollte unter Optionen --> Kommunikation --> Anschlusseinstellungen der richtige COM-Port (siehe vorheriger Abschnitt) eingestellt werden:

![__4](https://user-images.githubusercontent.com/20954551/62522534-2cbd7480-b832-11e9-9684-78f47b13083d.png)

Über 'Regler auslesen' sollte Trovis-View jetzt Daten erhalten - dies kann bis zu einer Minute dauern, also ist Geduld gefragt:

![5](https://user-images.githubusercontent.com/20954551/62522038-22e74180-b831-11e9-9eae-4839b4f4bfaa.png)

Wurden alle Daten ausgelesen (=es erschien keine Fehlermeldung), kann man jetzt alle Einstellungen des Reglers einsehen und ggf. auch ändern:

![6](https://user-images.githubusercontent.com/20954551/62522141-5c1fb180-b831-11e9-9530-a9eca1be0abf.png)

Wer an dieser Stelle angekommen ist, hat die Ersteinrichtung erfolgreich abgeschlossen und verfügt über die Möglichkeit, den Regler komfortabel einzustellen.

# Unix / Linux mit Bordmitteln

Unter *x erfolgt der Test wie in den meisten Fällen auf der Kommandozeile:

Wenn Python und PIP noch nicht installiert sind:  
`sudo apt-install python3 python-pip`

Minimalmodbus für Python installieren:  
`pip install minimalmodbus`

Python starten:  
`$ python3`

Testscript ausführen:  
`> import minimalmodbus`  
`> instrument = minimalmodbus.schnittstelle('/dev/ttyUSB0', 10) # richtige Schnittstelle wählen!!!`  
`> print(schnittstelle.read_register(0, 0))`  
`>>> 5576`  

Die Ausgabe sollte also das Reglermodell (bei mir: 5576) anzeigen.