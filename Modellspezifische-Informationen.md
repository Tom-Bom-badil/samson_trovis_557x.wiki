# Übersicht
Die Einstiegsseite für die 557x-Serie ist [hier](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme) zu finden. Eine tabellarische Übersicht der Regler findet sich in [diesem Dokument](https://www.samsongroup.com/document/t55000de.pdf). Eine Übersicht der technischen Spezifikation des verwendeten Modbusprotokolls findet man [hier](https://www.samsongroup.com/document/t54090de.pdf#page=6).

🔥 **Wichtiger Hinweis:** Die Modelle 5571, 5575, 5576 und 5579 sind Stand 09/2024 nicht mehr auf der Samson Webseite gelistet, der Großteil der modellspezifischen Dokumente ist somit dort auch nicht mehr im Menü verfügbar. Da die Sockel gleich zu sein scheinen (!bitte nochmal selbst anhand der Schaltpläne im Handbuch verifizieren!), scheint folgender Austausch im Fall eines defekten Reglers möglich zu sein, ohne dass dafür der Sockel komplett getauscht werden muss: 5575 --> 5573, 5576/5579 --> 5578.

# :end: 5571 (EOL)
Programmierbare SPS mit 17 Universaleingängen, 12 Relaisausgängen und Modbus.
* wird in der aktuellen Samson Reglerübersicht nicht mehr gelistet
* bisher liegen keine Erfahrungsberichte vor

[Handbuch](https://www.samsongroup.com/document/e55710de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos KT-Elektronik](https://www.kt-elektronik.de/akt/de-products-08.php)

# 5573
2 Heizkreise Rk1-Rk2, 1 WW-Kreis Rk4, 8 Sensoren, 0-10V, Modbus, KEIN Gerätebus, Zählerbus (M-Bus), Modbus Slave RS-232 + RS-485

[Übersicht](https://www.samsongroup.com/document/t55730de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Handbuch](https://www.samsongroup.com/document/e55730de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/details/automationssystemtype/5573/)

Bestätigte Anbindungen:

- [5573-001](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298158510) (ESP, [Wemos D1 Mini](https://www.wemos.cc/en/latest/d1/d1_mini.html), seitlich, 3->TxD, 6->RxD, 7->GND, 2->+5V)
- [5573-001](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298450003) (USB, [Waveshare USB TO RS232/485/TTL](https://www.waveshare.com/usb-to-rs232-485-ttl.htm), seitliche Buchse 1->RxD 7->GND 8->TxD)
- [5573-001](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298498195) (LAN, [USRIOT USR-TCP232-T2](https://www.pusr.com/products/serial-to-ethernet-converter-modules-usr-tcp232-t2.html), seitlich, 1->TxD, 8->RxD, 7->GND, 2->+5V)
- [5573-001](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1303832653) (Raspi seriell, seitlich, 1->TxD(Pi), 8->RxD(Pi), 7->GND,)

Achtung - die Beschaltungen weichen von der hier im Wiki unter 'Kabel' gezeigten ab!<br/>
Im Handbuch ist leider kein Pinout der Buchse enthalten.


# 5573-1
2 Heizkreise Rk1-Rk2, 1 WW-Kreis Rk4, 8 Sensoren, 0-10V, Modbus, KEIN Gerätebus, Zählerbus (M-Bus), Modbus Slave RS-232 + RS-485, Grafikdisplay

[Übersicht](https://www.samsongroup.com/document/t55730de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Handbuch](https://www.samsongroup.com/document/e55731de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/5573-1/)

Bestätigte Anbindungen:
- eine Anbindung über seriell, siehe [hier](https://www.mikrocontroller.net/topic/346223?page=1#6973170)
- eine weitere Anbindung über 0..10V (Loxone), siehe [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/wiki/Weitere-Anbindungen#loxone)

Im Handbuch ist leider kein Pinout der Buchse enthalten.


# :end: 5575 (EOL)
2 Heizkreise Rk1-Rk2, 1 WW-Kreis Rk4, 8 Sensoren, 0-10V, Modbus, Gerätebus, KEIN Zählerbus (M-Bus), KEIN Modbus Slave

Bestätigte Anbindungen:
- [edomi-fan](https://github.com/Tom-Bom-badil/samson_trovis_557x/discussions/6#discussioncomment-5204224) hat die Anbindung nach jahrelangem Rätseln geknackt :)


# :end: 5576 (EOL)
2 Heizkreise Rk1-Rk2, 1 WW-Kreis Rk4, 15 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus), Modbus Slave RS-232 + RS-485

[Übersicht](https://www.samsongroup.com/document/t55760de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Handbuch](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/5576.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/details/automationssystemtype/details/automationssystemtype/5576) &nbsp;&nbsp;&nbsp;&nbsp; [Beschaltung Buchse](https://www.samsongroup.com/document/t55760de.pdf#page=5)


Bestätigte Anbindungen:
- [5576-0003](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1297533387) (LAN, [USRIOT USR-TCP232-T2](https://www.pusr.com/products/serial-to-ethernet-converter-modules-usr-tcp232-t2.html), seitlich, 3->TxD, 6->RxD, 7->GND, 2->+5V)
- [5576](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298502301) (LAN, [USRIOT USR-TCP232-410S](https://www.pusr.com/products/modbus-serial-to-ethernet-converters-usr-tcp232-410s.html), seitlich)
- in meiner eigenen Heizung im operativen Einsatz (mit allen in der Anleitung aufgelisteten Adaptern getestet)


# :end: 5578 (EOL)
3 Heizkreise Rk1-Rk3, 1 WW-Kreis Rk4, 17 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus), Modbus Slave RS-232 + RS-485

[Übersicht](https://www.samsongroup.com/document/t55780de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Handbuch](https://www.samsongroup.com/document/e55780de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/details/automationssystemtype/details/automationssystemtype/5578/)

Bestätigte Anbindungen:
- [5578](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298406877) (LAN, [Aten SN3101](https://www.aten.com/de/de/products/datenkommunikation/secure-device-server/sn3101) + Digitus-Adapter, seitlich, 1->TxD, 2->RxD, 8->GND)
- läuft neuerdings ebenfalls bei mir als Bastel-Trovis auf Pins 1/8 (data) und 2/7 (Spannungsversorgung)


# 5578-E
3 Heizkreise Rk1-Rk3, 1 WW-Kreis Rk4, 14 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus), Modbus Slave nur RS-485, Ethernet

[Übersicht](https://www.samsongroup.com/document/t5578ede.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Handbuch](https://www.samsongroup.com/document/e5578ede.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/5578-e/)

Bestätigte Anbindungen:
- bisher keine

# :end: 5579 (EOL)
3 Heizkreise Rk1-Rk3, 1 WW-Kreis Rk4, 17 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus), Modbus Slave RS-232 + RS-485

[Übersicht](https://www.samsongroup.com/document/t55790de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Handbuch](https://www.samsongroup.com/document/e55790de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/details/automationssystemtype/5579) &nbsp;&nbsp;&nbsp;&nbsp; [Beschaltung Buchse](https://www.samsongroup.com/document/t55790de.pdf#page=5)

Bestätigte Anbindungen:
- läuft bei mir als Bastel-Trovis mit demselben Adapter wie die 5576