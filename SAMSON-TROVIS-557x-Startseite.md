# Wozu dieses Projekt? (Seite noch im Aufbau)

Ziel ist das Lesen und Visualisieren der Parameter und Betriebsdaten von Samson Trovis 557x Heizungsreglern über LAN und/oder USB.

Das Plugin wird für eine Trovis 5576-0003 entwickelt, sollte jedoch auch auf allen anderen Modellen mit Modbus-Schnittstelle lauffähig sein (z.B. 5571, 5573, 5578, 5579 - mangels Reglern nicht getestet).
# Wie funktioniert das?

Das Projekt besteht aus 3 Teilen:

* Einem speziell gefertigten seriellen Kabel und dem richtigen Setup der Schnittstelle für die Kommunkation PC <--> Regler. Natürlich sollte auch das nicht ganz preiswerte Originalkabel von KT-Elektronik (USB-Converter 3) hier seinen Dienst tun; dann ist der Regler aber nicht über LAN erreichbar.
* einer Erweiterung für [smarthomeNG](https://github.com/smarthomeNG/smarthome/wiki) zum Lesen und Aufbereiten der Daten („Plugin“),
* einer Erweiterung für die [smartVISU](https://github.com/Martin-Gleiss/smartvisu/wiki) zum Anzeigen der Daten („Widget“).  --> ToDo

Grundsätzlich verfügen die Regler -je nach Modell- über verschiedene Schnittstellen:

- ein Gerätebus (vermutlich SPI) zur Kommunikation mit einem Leitsystem,
- ein Zählerbus für einen oder mehrere Wärmemengenzähler,
- ein serieller Bus (RS232 mit Modbus RTU) zur Kommunikation mit Trovis View und anderen Systemen.

In diesem Projekt wird der serielle Bus verwendet, um 16-bit Speicherplätze ("Register") und Einzelbits ("Coils") mit den Einstellungen und Betriebswerten in regelmäßigen Intervallen auszulesen.

Für nicht-5576-Modelle ist ggf. die Liste der verfügbaren Register und Coils anzupassen (eine Liste aller lesbaren Reister und Coils der Standard-Firmware ist im Projekt enthalten; allerdings machen nicht alle Register und Coils auf jedem Regler Sinn (je nach Ausstattung des Reglers)).


# Kann ich das Plugin/Widget erweitern?

Sofern Du bereits ein System für Dein 'Smarthome' einsetzt, kannst Du die Daten natürlich auch von smartHomeNG an Dein bestehendes System liefern lassen (z.B. KNX) und mit dem bereits vorhandenen System visualisieren.

smartHomeNG ist in der Programmiersprache Python geschrieben. Die smartVISU verwendet HTML, php (erweitert durch die Template-Engine TWIG) und jQuery.

Auch Erweiterungen und Anpassungen sind natürlich jederzeit möglich - Kenntnis der genannten Programmiersprachen vorausgesetzt. In diesem Fall würde ich mich über eine Rückmeldung freuen - vielleicht sind die Änderungen ja auch für andere Nutzer interessant ...