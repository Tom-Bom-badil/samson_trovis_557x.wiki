

==================> Seite zur Zeit in Bearbeitung <=========================


**[Update #1] [11-2019]**

Negative Temperaturen wurden aufgrund eines Programmierfehlers im Plugin als positive Temperaturen gelogged (technisch: unsigned INT war implementiert, aber signed INT war zu verwenden).

Ist in der aktuellen Version des shNG-Plugins gefixed.


**[Update #2] [10-2021]**

Berichte von 5573-Nutzern: Das für die 5576 entwickelte shNG-Plugin greift teilweise auf Register zu, die es in der 5573 nicht gibt. Eine entsprechende Routine zur Fehlerbehandlung wurde eingefügt, so dass die Logfiles jetzt keine solchen Fehlermeldungen mehr aufweisen und ungültige Bereichsangaben nicht mehr zum Abbruch der Ausleseschleife führt. Eine manuelle Anpassung der Register- und Coils-Listen ist damit nicht mehr notwendig.


**[Update #3] [07-2022]**

Mittlerweile scheinen die hier hinterlegten Register- und Coil-Dateien recht gut herumzukommen. Etliche neue Plugins und Modbus-Adaptionen basieren darauf. Daher hier eine Link-Sammlung auf erfolgreiche Projekte und Info-Sammlungen. Bitte gern anschreiben, falls ein Link fehlt:

- [FHEM]
- [FHEM2]
- [OpenHAB]
- [ESP8266-Tasmota] https://github.com/arendst/Tasmota/issues/9586, https://github.com/arendst/Tasmota/pull/16351, https://tasmota.github.io/docs/Smart-Meter-Interface/#trovis-557x-modbus, https://tasmota.github.io/docs/Modbus-Bridge, 
- [Loxone] https://benjaminhanke.de/baublog/technik/smarte-heizungssteuerung-mit-samson-trovis-5573-1-loxone/
- [Diskussion auf microcontroller.net]https://www.mikrocontroller.net/topic/346223

... sowie einige weitere, persönliche Projekte.


**[Update #4] [10-2022]**

Bei einem unregelmäßigen Besuch der Seite von Samson die große Überraschung: Sowohl die Firmware als auch das notwendige Update-Programm stehen jetzt zum Download zur Verfügung!

Ganz großes Kino, Samson - vielen Dank dafür!

In einer Windows7-VM wurde der Regler mittels VCom (COM1:, siehe Anleitung oben) problemlos auf die aktuellste Version 2.61 geflashed. Dauert gefühlt 10 Minuten mit dem üblichen Bauchgefühl bei Firmware-Updates - aber lief auf Anhieb. Nur ein Kaltstart (Sicherung raus, 10s warten, Sicherung rein) wurde nach dem Update von mir gemacht, obwohl nicht zwingend vorgeschrieben ...


**[Update #5] [10-2022]**

Der User Volker V. (@volki21) im Microcontroller-Forum hat schon vor einiger Zeit herausgefunden, wie sich die hier gepostete Hardwarelösung erweitern lässt, so dass man mittels Trovis View (PC), 55Viewer (Handy) oder beliebigen anderen Modbus-Clients (z.B. Eigenbau) per IP über Netzwerk / WLAN auf die Trovis zugreifen kann. Der ABSOLUTE Hammer!

**Danke Volki21** - ich arbeite gerade eine 'allgemeintaugliche' Schritt-für-Schritt Anleitung dafür aus, die die Schnittstelle /dev/trovis wie hier in der Anleitung beschrieben nutzt. Kommt in den nächsten Tagen genau hier ...

