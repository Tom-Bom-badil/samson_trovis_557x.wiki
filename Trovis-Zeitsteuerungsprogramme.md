_Vorweg: Vielen Dank an @macsobeck aus dem KNX User Forum, der diese Informationen von Samson besorgt hat!_

Die 3.000er Register enthalten die Zeitsteuerungsfunktionen der Trovis für

* Wochenzeitprogramme,
* Feiertage,
* Ferienzeiten.

> _Hinweis:_ Der Zugriff auf die Zeitfunktionen mit den Standard-Modbus-Funktionen 0x03 (Read Holding Register), 0x06 (Write Single Register) und 0x01 (Write Multiple Registers) ist erst ab Firmwares >V1.85 möglich. Bis 1.85 wurden dafür Modbus-Sonderfunktionen benutzt. Ein Upate auf eine aktuelle Firmware wird daher empfohlen.

## Hinweise zu Wochenzeitprogrammen
Die Speicherung der Wochenzeitprogramme erfolgt blockweise je

* Regelkreis (Beispiel: Register 3000-3041=RK1),
* Wochentag (Beispiel: Register 3000-3005=RK1 Montag, 3006-3011=Dienstag)
* 4h-Periode (z.B. Register 3000=RK1 Montag 00:00-03:59, 3001=RK1 Montag 04:00-07:59).

Jeder Wochentag ist 6 Hauptperioden aufgeteilt, in denen im 15-Minuten-Takt geschaltet werden kann. Die Bits 2^0...2^3 entsprechen dabei der ersten Stunde, 2^4...2^7 der zweiten, 2^8...2^11 der dritten und 2 ^12...2^15 der vierten.

> Zur Erinnerung: Modbus-Register haben eine Größe von 16 bit. Somit können darin 16 Zustände gespeichert werden.<br/>
Jede Schaltzeit der Trovis steht für 15 Minuten; 16 Zustände x je 15 Minuten = 240 Minuten = 4 Stunden.<br/>
Ein 24h-Tag erfordert somit 6 Register á 4 Stunden.<br/>
Eine komplette "Schaltwoche" für einen Regelkreis erfordert somit 7 Tage x 6 Register = 42 Register.

Innerhalb eines Zeitsteuerungs-Registers repräsentieren die einzelnen Bits von rechts nach links jeweils eine 15 Minuten Schaltzeit; jedes Nibble (Halbbyte) steht für eine komplette Stunde:

* 0000 0000 0000 0000 = gesamter Zeitraum aus (z.B. 00:00-04:00)<br/>
* 0000 0000 0000 0001 = erste Viertelstunde an (z.B. 00:00-00:15)<br/>
* 0000 0000 0000 0010 = zweite Viertelstunde an (z.B. 00:15-00:30)<br/>
* 0000 0000 0000 0011 = erste halbe Stunde an (z.B. 00:00-00:30)<br/>
* 0000 0000 0000 1111 = erste Stunde an (z.B. 00:00-01:00)<br/>
* 1000 0000 0000 0000 = letzte Viertelstunde an (z.B. 03:45-04:00)<br/>
* 1100 0000 0000 0000 = letzte halbe Stunde an (z.B. 03:30-04:00)<br/>
* 1111 0000 0000 0000 = letzte Stunde an (z.B. 03:00-04:00)<br/>
* 1111 1111 1111 1111 = gesamter Zeitraum an (z.B. 00:00-04:00)<br/>

Man kann sich das wie auf älteren, mechanischen Zeitschaltuhren vorstellen, die gern für Weihnachtsbaumbeleuchtungen verwendet wurden. Dort musste man in einem sich langsam drehenden 24h Tageskreis zum Einschalten auch einen kleinen Schaltnippel hereindrücken - dieser entspricht hier einem gesetzten Bit, nur dass die Reihenfolge umgekehrt ist (es wird von rechts nach links gelesen).

> Wichtig: Einen Zylus Aus->Ein->Aus bezeichnet man als Nutzungszeitintervall. Bei 6 Bytes pro Tag x 16 Bit = 96 bits sind theoretisch 48 Zyklen pro Tag möglich. Nach Auskunft von Samson sind aber Regler und Reglerzubehör nur für maximal 3 Intervalle pro Tag ausgelegt (selbst wenn mehr angezeigt werden können). Die korrekte Verarbeitung von mehr als 3 Nutzungsintervallen pro Tag kann somit funktionieren, ist aber nicht garantiert! (Erfahrungswerte sind willkommen!)

## Feiertage

Maximal 20 einzelne Feiertage können als fortlaufene Liste in den Registern 3500...3519 hinterlegt werden. Die Liste gilt am ersten Register mit dem Wert '0' als beendet (die Verarbeitung wird abgebrochen); Einträge können jedoch mittels '9999' ungültig gemacht werden, ohne die Verarbeitung abzubrechen. Die Anzeige '99.99.' erfolgt dann aber auch am Regler.

## Ferienzeiträume

Maximal 10 Ferienzeiträume sind in 3520-3549 in jeweils 3 aufeinanderfolgenden Registern als 'Start, Stop, Regelkreise' speicherbar. Die zu steuernden Regelkreise sind dabei binär codiert (2^0=1=HK1, 2^1=2=HK2, 2^2=4=HK3, 2^3=8=WW). Der Wert '1' gilt somit für HK1, der Wert '6' für HK2+HK3, der Wert '11' für HK3+WW usw.

Auch Ferienzeiträume werden als Liste verarbeitet. Das erste Auftreten von '0' (egal ob als Datum oder Regelkreis) bricht somit die Verarbeitung ab. Von der Benutzung von '9999' wie bei Feiertagen rät Samson ab; sie scheint aber nicht explizit verboten zu sein. Zu beachen ist, dass beim Löschen eines Zeitraums alle 3 Register auf '0' gesetzt werden sollten.