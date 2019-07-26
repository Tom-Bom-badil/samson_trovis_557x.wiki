Um eine Kommunikation mit dem Regler aufzubauen, wird folgendes benötigt:

* ein TTL-USB-, TTL-LAN- oder TTL-WiFi-Adapter  (ich selbst verwende diesen hier von der Firma USRIOT, da ich von denen bereits einen gut funktionierenden RS485-Adapter an meiner Helios KWL im Einsatz habe, und will demnächst diesen hier ausprobieren),
* ein serielles Kabel (Marke 'Eigenbau') für die Verbindung des Adapters mit der seitliche Buchse am Gerät,
* eine virtuelle Software-Schnittstelle, über die der Computer (z.B. Raspi, NAS oder PC) mit dem Regler kommuniziert.

Wenn man irgendwo noch ein altes netzwerkkabel herumzuliegen hat, betragen die Kosten beim Elfin-Adapter also gerade einmal ~10€ und etwas Bastelzeit.

Hinweis:
Bei Unix-basierten Systemen (z.B. Rasbian, Debian, Ubuntu etc) kann man sich mit bordmitteln die viruelle Schittstelle erstellen (siehe Seite zur Installation).
 
Für Windows liefern einige Adapterhersteller bereits entsprechende Treiber für eine virtuelle Schnittstellen mit (z.B. die Windows-Software VCOM). Hier ist nach Angaben einiger Nutzer zu beachten, dass kein zu hoher COM-Port für die Schnittstelle gewählt wird (bei einem User funktionierte COM14 nicht; nach Umstellung auf COM1 lief dann alles problemlos).

Ein guter Test unter Windows ist das kostenlose Trovis View: Adapter mittels Kabeln mit Regler sowie LAN/USB verbinden, Virtuellen Port COMx erstellen, Trovis View auf COMx einstellen, Regler auslesen --> wenn kein Fehler kommt, ist alles ok).