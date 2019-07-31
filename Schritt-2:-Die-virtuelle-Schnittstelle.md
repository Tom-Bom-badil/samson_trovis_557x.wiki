Bei Unix-basierten Systemen (z.B. Rasbian, Debian, Ubuntu etc) kann man sich mit Bordmitteln die virtuelle Schittstelle erstellen (siehe weiter unten).
 
Für Windows liefern einige Adapterhersteller bereits entsprechende Treiber für eine virtuelle Schnittstellen mit (z.B. die Windows-Software VCOM). Hier ist nach Angaben einiger Nutzer zu beachten, dass kein zu hoher COM-Port für die Schnittstelle gewählt wird (bei einem User funktionierte COM14 nicht; nach Umstellung auf COM1 lief dann alles problemlos).

# Test, ob Adapter und Kabel funktionieren

Ein guter Test, ob Kabel und Adapter funktionieren, ist unter Windows das kostenlose TrovisView. Folgendes wird benötigt:

* [Trovis-View](https://www.samson.de/de/service-support/downloads/trovis-view/) von der Herstellerseite (Achtung, auf die richtige Version für 'Trovis 5500' achten!)
* [VCOM](https://www.usriot.com/e/search/result/?searchid=162#!Downloads) (oder ähnliche Software) 


: Adapter mittels Kabeln mit Regler sowie LAN/USB verbinden, Virtuellen Port COMx erstellen, Trovis View auf COMx einstellen, Regler auslesen --> wenn kein Fehler kommt, ist alles ok).