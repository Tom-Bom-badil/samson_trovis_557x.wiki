
****[Wichtig - bei einer bereits laufenden Konfiguration bitte diesen Issue beachten - vielen Dank!](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3)

# Wozu dieses Projekt?

Ziel ist das Lesen und Visualisieren der Parameter und Betriebsdaten von Samson Trovis 557x Heizungsreglern über Netzwerk und/oder USB.

Das Programm wird für eine Trovis 5576-0003 entwickelt, sollte jedoch auch auf allen anderen Modellen mit Modbus-Schnittstelle lauffähig sein (z.B. 5571, 5573, 5578, 5579 - das wurde mangels Reglern aber nicht getestet).

![Beispiel](https://user-images.githubusercontent.com/20954551/196255234-71de8463-4bf9-4b84-9c23-816d685632e4.png)


> Aufgrund der vielen Rückfragen (siehe auch [hier](https://www.mikrocontroller.net/topic/346223)):
> Leider gibt es schlechte Nachrichten für alle Besitzer der weit verbreiteten 5575 bzw. des OEM Pewo PCR06 - dieses Modell hat _**keinen**_ Modbus und kann deshalb nicht 'angezapft' werden. Ein Umbau auf ein anderes Modell (wie bei mir) ist natürlich möglich, erfordert jedoch nicht nur einen Tausch des Reglers selbst, sondern auch des darunter befindlichen Sockels. Die Reglereinstellungen nach dem Umbau sind dieselben, also vorher Werte notieren!


# Wie funktioniert das?

Das Projekt besteht aus 3 Teilen:

* Einem speziell gefertigten seriellen Kabel und dem richtigen Setup der Schnittstelle für die Kommunkation PC <--> Regler. Natürlich sollte auch das nicht ganz preiswerte Originalkabel von KT-Elektronik (USB-Converter 3) hier seinen Dienst tun; dann ist der Regler aber nicht über LAN erreichbar,
* Einer Erweiterung für [smarthomeNG](https://github.com/smarthomeNG/smarthome/wiki) zum Lesen und Aufbereiten der Rohdaten („Plugin“),
* Einer Erweiterung für [smartVISU](https://github.com/Martin-Gleiss/smartvisu/wiki) zum Anzeigen der Daten („Widget“) --> in Arbeit, siehe Bild.

Grundsätzlich verfügen die Regler -je nach Modell- über verschiedene Schnittstellen:

* Einen Gerätebus (vermutlich SPI) zur Kommunikation mit einem Leitsystem.
* Einen Zählerbus für einen oder mehrere Wärmemengenzähler.
* Einen seriellen Bus (RS232 mit Modbus RTU), z.B. zur Kommunikation mit Trovis View.

In diesem Projekt wird der serielle Bus verwendet, um sogenannte "Register" (16-bit Speicherplätze, engl. Parameters --> PA1..n) und "Schalter" (Einzelbits, engl. Coils --> CO1..n) mit den vorhandenen Einstellungen und Betriebswerten in regelmäßigen Intervallen auszulesen.

Für nicht-5576-Modelle ist ggf. die Liste der verfügbaren Register und Coils anzupassen (eine Liste aller lesbaren Reister und Coils der Standard-Firmware ist im Projekt enthalten; allerdings machen nicht alle Register und Coils auf jedem Regler Sinn (je nach Ausstattung des Reglers)).

> Nachtrag Stand 01/2022: Meines Wissens wurde dieses Plugin mittlerweile auch in Richtung FHEM und OpenHAB migriert - Schritt 1 (Kabel) bleibt derselbe. Viel Erfolg!

# Was wird benötigt, und was kostet das?

Um eine Kommunikation mit dem Regler aufzubauen, wird folgendes benötigt:

* Ein **TTL-USB-, TTL-LAN- oder TTL-WiFi-Adapter**  (ich selbst verwende den [USR-TCP232-T2](https://www.usriot.com/products/serial-ttl-to-ethernet-module.html), da ich von dieser Firma bereits einen gut funktionierenden RS485-Adapter an meiner Helios KWL im Einsatz habe, und will demnächst den [Elfin-EE10](http://www.hi-flying.com/elfin-ee10-elfin-ee11) ausprobieren); weiterhin habe ich auch erfolgreich einen [Standard-USB-FTDI-Adapter](https://www.amazon.de/gp/product/B01N9RZK6I) ausprobiert, wie er auch für das Flashen von ESP-Modulen verwendet wird.
* Ein **altes LAN- oder RJ45-Telefonkabel mit 8 Pins** für die Verbindung des Adapters mit der seitliche Buchse am Gerät (=serielles Kabel Marke 'Eigenbau'). Wer sauber und schick arbeiten möchte, besorgt sich noch eine passende [**Buchsenleiste**](https://www.reichelt.de/Buchsenleisten/2/index.html?ACTION=2&LA=2&GROUPID=7435) (weiblich/female) für den Anschluß des Kabels an den Adapter, sowie etwas **Schrumpfschlauch** für die Isolierung der einzelnen Pins nach dem Löten.
* Eine **virtuelle Software-Schnittstelle**, über die der Computer (z.B. Raspi, NAS oder PC) mit dem Regler kommuniziert. Diese kann entweder mit Bordmitteln oder als kostenloser Download realisiert werden.

Als Werkzeug wird ein **Lötkoben mit dem üblichen Lötzubehör** benötigt (zum Anlöten des Kabels an die Buchsenleiste oder direkt an den TTL-Adapter).

Wenn man irgendwo also noch ein altes Netzwerkkabel herumzuliegen hat, liegen die Kosten mit einem günstigen USB-Adapter unter **10 Euro**; mit einem LAN-Adapter geringfügig mehr.

# Kann ich das Plugin/Widget erweitern?

Sofern Du bereits ein System für Dein 'Smarthome' einsetzt, kannst Du die Daten natürlich auch von smartHomeNG an Dein bestehendes System liefern lassen (z.B. KNX, MQTT) und mit dem bereits vorhandenen System visualisieren.

smartHomeNG ist in der Programmiersprache Python geschrieben. Die smartVISU verwendet HTML, php (erweitert durch die Template-Engine TWIG) und jQuery.

Auch Erweiterungen und Anpassungen sind natürlich jederzeit möglich - Kenntnis der genannten Programmiersprachen vorausgesetzt. In diesem Fall würde ich mich über eine Rückmeldung freuen - vielleicht sind die Änderungen ja auch für andere Nutzer interessant ...