Um eine Kommunikation mit dem Regler aufzubauen, wird folgendes benötigt:

* ein **TTL-USB-, TTL-LAN- oder TTL-WiFi-Adapter**  (ich selbst verwende den [USR-TCP232-T2](https://www.usriot.com/products/serial-ttl-to-ethernet-module.html), da ich von dieser Firma bereits einen gut funktionierenden RS485-Adapter an meiner Helios KWL im Einsatz habe, und will demnächst den [Elfin-EE10](http://www.hi-flying.com/elfin-ee10-elfin-ee11) ausprobieren),
* ein **altes LAN- oder RJ45-Telefonkabel mit 8 Pins** für die Verbindung des Adapters mit der seitliche Buchse am Gerät (=serielles Kabel Marke 'Eigenbau'),
* wer sauber und schick arbeiten möchte, besorgt sich noch eine [**Buchsenleiste**](https://www.reichelt.de/Buchsenleisten/2/index.html?ACTION=2&LA=2&GROUPID=7435) (weiblich/female) für den Anschluß des Kabels an den Adapter (entweder passend zur Anzahl der Adapte-Pins oder eine 40-polige, die später auf die benötigten Pins gekürzt wird), sowie etwas **Schrumpfschlauch** für die Isolierung der einzelnen Pins nach dem Löten,
* eine **virtuelle Software-Schnittstelle**, über die der Computer (z.B. Raspi, NAS oder PC) mit dem Regler kommuniziert.

Als Werkzeug wird ein **Lötkoben mit dem üblichen Lötzubehör** benötigt (zm Anlöten des Kabels an die Buchsenleiste oder direkt an den TTL-Adapter).

Wenn man irgendwo also noch ein altes Netzwerkkabel herumzuliegen hat, betragen die Kosten mit einem Elfin-Adapter also gerade einmal **~10-15 Euro** und etwas Bastelzeit.

Hinweis:
Bei Unix-basierten Systemen (z.B. Rasbian, Debian, Ubuntu etc) kann man sich mit bordmitteln die viruelle Schittstelle erstellen (siehe Seite zur Installation).
 
Für Windows liefern einige Adapterhersteller bereits entsprechende Treiber für eine virtuelle Schnittstellen mit (z.B. die Windows-Software VCOM). Hier ist nach Angaben einiger Nutzer zu beachten, dass kein zu hoher COM-Port für die Schnittstelle gewählt wird (bei einem User funktionierte COM14 nicht; nach Umstellung auf COM1 lief dann alles problemlos).

Ein guter Test unter Windows ist das kostenlose Trovis View: Adapter mittels Kabeln mit Regler sowie LAN/USB verbinden, Virtuellen Port COMx erstellen, Trovis View auf COMx einstellen, Regler auslesen --> wenn kein Fehler kommt, ist alles ok).