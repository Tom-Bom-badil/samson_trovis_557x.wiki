Die folgende Liste enthält RS232-Adapter, die in verschiedenen Projekten getestet wurden.

> Sollte in dieser Liste etwas fehlen, unvollständig oder falsch sein, bitte [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3) eine Kurzbeschreibung posten - vielen Dank!

# LAN/WLAN
* [USR-TCP232-T2](https://www.usriot.com/products/serial-ttl-to-ethernet-module.html) :thumbsup:<br/>Der Standardadapter in diesem Projekt, der häufig verwendet wird. Spannungsversorgung 5V direkt von der Trovis. Die [ursprüngliche Anleitung](https://github.com/Tom-Bom-badil/samson_trovis_557x/wiki/Schritt-1:-Datenkabel-anfertigen) wurde für diesen Adapter geschrieben.
* [USR-K7](https://www.pusr.com/products/ethernet-to-uart-modules-usr-k7.html) :thumbsup:<br/>Schön klein - so klein, dass man ihn sogar im Gehäuse der Trovis verbauen kann. Mit TCP/RTU Umsetzer. Aber Achtung:<br/>- sehr kleine Pins mit 2,03 statt 2,54mm Abstand (KEIN Standard-Lochraster!). Lötkenntnisse empfohlen,<br/>- Versorgungsspannung 3.0-3.6V 130mA, extra Spannungswandler 5V -> 3V3 erforderlich.<br/> Anleitung [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/wiki/Nachtrag:-Weitere-von-mir-getestete-Adapter#usr-k7).
* USR-TCP232-E2 :thumbsup:<br/>Mittlerweile der von mir empfohlene Adapter, da er die Vorteile des K7 hat, aber einfacher und wie in der ursprünglichen Anleitung beschrieben zu verbauen ist. Beschreibung [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/wiki/Nachtrag:-Weitere-von-mir-getestete-Adapter#usr-tcp232-e2).
* [USR-DR301 (Hutschiene)](https://www.pusr.com/products/din-rail-rs232-to-ethernet-converters-usr-dr301.html) :thumbsup:<br/>Getestet im [KNX-Projekt](https://knx-user-forum.de/forum/öffentlicher-bereich/knx-eib-forum/1815748-heizungsregler-samson-trovis-557x-an-knx-gateway-mit-openknx?p=1819919#post1819919) - danke @oefchen!
* [Elfin-EE10](http://www.hi-flying.com/elfin-ee10-elfin-ee11) :wrench:<br/>(warte auf Rückmeldung)

# USB
* [FT232RL (RS232, AZDelivery)](https://www.az-delivery.de/products/ftdi-adapter-ft232rl?variant=36542809426) :thumbsup:<br/>Der erste Adapter, der damals von mir erfolgreich an der Trovis getestet wurde.<br/>Es ist derselbe "Billig-Adapter", der auch für die Programmierung von ESP's verwendet wird.
* [FT232RL/CH343G (Waveshare)](https://www.waveshare.com/usb-to-rs232-485-ttl.htm) :thumbsup:

# ESP's (Espressif 'System on a chip' Platform)
* [ESP-01](https://www.mikrocontroller.net/topic/346223?page=1#6456274) :thumbsup:
* [Wemos D1](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298158510) :thumbsup:

# SPS (Speicherprogrammierbare Steuerungen)
* [SIMATIC S7-1200](https://www.mikrocontroller.net/topic/346223?page=1#4084755) :thumbsup:
* [Wago 750-889](https://www.sps-forum.de/threads/modbus-rtu-750-889-trovis-5579.97677/) :thumbsup:

# KNX
* [Masifi Modbus KNX Gateway](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1308986999) :thumbsup:<br/>Mittlerweile gibt es zwei mir bekannte (und funktionierende) Trovis-Implementierungen mit diesem Modul. Zur Anbindung der Trovis wird noch ein zusätzlicher RS232/RS485-Konverter benötigt.