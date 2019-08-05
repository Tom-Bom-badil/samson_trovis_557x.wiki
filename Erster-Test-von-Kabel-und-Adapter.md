# Windows mit Trovis View (USB-Version)

Ein guter Test, ob Kabel und Adapter funktionieren, ist unter Windows das kostenlose [Trovis-View](https://www.samson.de/de/service-support/downloads/trovis-view/) des Reglerherstellers.



Nach der Installation und dem ersten Aufruf von Trovis-View bitte den richtigen Regler und die korrekte Firmware-Version auswählen (notfalls 1x Regler stromlos machen (Sicherung raus und wieder rein - beim Hochfahren zeigt der Regler die Firmware-Version an, z.B. '2.21'). Dann sollte unter Optionen --> Kommunikation --> Anschlusseinstellungen der richtige COM-Port (siehe oben) eingestellt werden.

Über 'Regler auslesen' sollte Trovis-View jetzt Daten erhalten (dauert ca. 40s).


# Linux mit Bordmitteln

Wenn Python und PIP noch nicht installiert sind:  
`sudo apt-install python3 python-pip`

Minimalmodbus für Python installieren:  
`pip install minimalmodbus`

Python starten:  
`$ python3`

Testscript ausführen:  
`> import minimalmodbus`  
`> instrument = minimalmodbus.schnittstelle('dev/ttyUSB0', 10) # richtige Schnittstelle!!!`  
`> print(schnittstelle.read_register(0, 0))`  
`>>> 5576`  

Die Ausgabe von Register 0 sollte also das Reglermodell (bei mir: 5576) ausgeben.