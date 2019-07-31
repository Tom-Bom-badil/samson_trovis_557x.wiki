# Test, ob Adapter und Kabel funktionieren (Windows, USB-Version)

Ein guter Test, ob Kabel und Adapter funktionieren, ist unter Windows das kostenlose Trovis-View. Folgendes wird benötigt:

* USB-TTL-Adapter mit dem speziell dafür angefertigten Kabel (siehe Schritt 1),
* [Trovis-View](https://www.samson.de/de/service-support/downloads/trovis-view/) von der Herstellerseite (Achtung, auf die richtige Version für 'Trovis 5500' achten!)

In aktuellen Windows-Versionen (ab Win7) wird ein USB-TTL-Adapter nach dem Einstecken normalerweise automatisch erkannt und eine Schnittstelle 'COMx' (x=nächster freier COM-Port) eingerichtet. Welcher Port verwendet wird, lässt sich über den Gerätemanager ermitteln. Bitte den Port notieren, da wir diesen später noch in Trovis-View brauchen.

Nach der Installation und dem ersten Aufruf von Trovis-View bitte den richtigen Regler und die korrekte Firmware-Version auswählen (notfalls 1x Regler stromlos machen (Sicherung raus und wieder rein - beim Hochfahren zeigt der Regler die Firmware-Version an, z.B. '2.21'). Dann sollte unter Optionen --> Kommunikation --> Anschlusseinstellungen der richtige COM-Port (siehe oben) eingestellt werden.

Über 'Regler auslesen' sollte Trovis-View jetzt Daten erhalten (dauert ca. 40s).




Bei Unix-basierten Systemen (z.B. Rasbian, Debian, Ubuntu etc) kann man sich mit Bordmitteln die virtuelle Schittstelle erstellen (siehe weiter unten).
 
Für Windows liefern einige Adapterhersteller bereits entsprechende Treiber für eine virtuelle Schnittstellen mit (z.B. die Windows-Software VCOM). Hier ist nach Angaben einiger Nutzer zu beachten, dass kein zu hoher COM-Port für die Schnittstelle gewählt wird (bei einem User funktionierte COM14 nicht; nach Umstellung auf COM1 lief dann alles problemlos).

* [VCOM](https://www.usriot.com/e/search/result/?searchid=162#!Downloads) (oder ähnliche Software) 






Nach der Installation der VCOM-Software muß der verwendete Adapter


: Adapter mittels Kabeln mit Regler sowie LAN/USB verbinden, Virtuellen Port COMx erstellen, Trovis View auf COMx einstellen, Regler auslesen --> wenn kein Fehler kommt, ist alles ok).