In einigen Projekten wurden Geräte anders angebunden, als es hier im Wiki beschrieben ist. Dies scheint teilweise abhängig von Modell, Hardwarerevision und Softwarerevision zu sein. Daher hier der Versuch, die bekannten Informationen auf einer Seite zu bündeln.

# Übersicht
Die Einstiegsseite für die 557x-Serie ist [hier](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme) zu finden. Eine tabellarische Übersicht der Regler findet sich in [diesem Dokument](https://www.samsongroup.com/document/t55000de.pdf).

# Geräte-Updates
Mittlerweile bietet Samson auch öffentlich Firmware-Updates an. Dazu auf die Seite des [Reglers](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme) gehen - unter 'Downloads' findet sich sowohl das Update-Tool als auch die aktuelle Firmware. Die Einstellungen im Update-Tool entsprechen denen in TrovisView.

# TrovisView
Die Standardsoftware von Samson findet man [hier](https://www.samsongroup.com/de/service-support/downloads/trovis-view/). **Achtung** - nicht gleich den ersten Link anklicken, sondern nach unten zu "Regler und Automationssysteme" scrollen und den Tab "Trovis 5500" auswählen.

Die Mindestanforderungen für TrovisView sowie die unterstützten Adapter stehen [hier](https://www.samsongroup.com/document/t66610de.pdf). Der Hersteller der Adapter verkauft nach telefonischer Auskunft nicht an Privatpersonen - daher ist der Weg über die serielle Schnittstelle für 'Privatiers' der einzige, um den Regler per TrovisView sowie mit anderer Software auszulesen.

Verwirrend ist [diese Information](https://www.kt-elektronik.de/n1/pdf/KTUSB/EB_11995_USB-CO3_DE007.pdf#page=4) (Seite 4) - offensichtlich ist es doch möglich, die 5575 mit Updates zu versehen und die Werte des Reglers über TrovisView auszulesen. Nur eben nicht über Modbus - es scheint der Gerätebus hierfür verwendet zu werden.

# 5571
* programmierbare SPS mit 17 Universaleingängen, 12 Relaisausgängen und Modbus
* wird in der aktuellen Samson Reglerübersicht nicht mehr gelistet
* bisher liegen keine Erfahrungsberichte vor<br/>
[Handbuch](https://www.samsongroup.com/document/e55710de.pdf) [Infos KT-Elektronik](https://www.kt-elektronik.de/akt/de-products-08.php)

# 5573
2 Heizkreise Rk1-Rk2, 1 WW-Kreis Rk4, 8 Sensoren, 0-10V, Modbus, KEIN Gerätebus, Zählerbus (M-Bus)

[Handbuch](https://www.samsongroup.com/document/e55730de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/details/automationssystemtype/5573/)

Bestätigte Anbindungen:
- [5573-0001](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298450003) (USB, [Waveshare USB TO RS232/485/TTL](https://www.waveshare.com/usb-to-rs232-485-ttl.htm), seitliche Buchse 1->RxD 7->GND 8->TxD)
- [5573-0001](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298498195) (LAN, [USRIOT USR-TCP232-T2](https://www.pusr.com/products/serial-to-ethernet-converter-modules-usr-tcp232-t2.html), seitlich, 1->TxD, 8->RxD, 7->GND, 2->+5V)

# 5573-1
2 Heizkreise Rk1-Rk2, 1 WW-Kreis Rk4, 8 Sensoren, 0-10V, Modbus, KEIN Gerätebus, Zählerbus (M-Bus)

[Handbuch](https://www.samsongroup.com/document/e55731de.pdf) &nbsp;&nbsp;&nbsp;&nbsp; [Infos Samson](https://www.samsongroup.com/de/produkte-anwendungen/produkte/automationssysteme/5573-1/)

Bestätigte Anbindungen:
- bisher keine

# 5576
2 Heizkreise Rk1-Rk2, 1 WW-Kreis Rk4, 15 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus)

# 5578
3 Heizkreise Rk1-Rk3, 1 WW-Kreis Rk4, 17 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus)

# 5578-E
3 Heizkreise Rk1-Rk3, 1 WW-Kreis Rk4, 14 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus), Ethernet

Bestätigte Anbindungen:
- bisher keine

# 5579
3 Heizkreise Rk1-Rk3, 1 WW-Kreis Rk4, 17 Sensoren, 0-10V, Modbus, Gerätebus, Zählerbus (M-Bus)