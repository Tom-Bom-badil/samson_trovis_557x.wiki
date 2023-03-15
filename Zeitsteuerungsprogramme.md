Die 3.000er Register enthalten die Zeitsteuerungsfunktionen der Trovis für

* Wochenzeitprogramme,
* Feiertage,
* Ferienzeiten.

> _Hinweis:_ Der Zugriff auf die Zeitfunktionen mit den Standard-Modbus-Funktionen 0x03 (Read Holding Register), 0x06 (Write Single Register) und 0x01 (Write Multiple Registers) ist erst ab Firmwares >V1.85 möglich. Bis 1.85 wurden dafür Modbus-Sonderfunktionen benutzt. Ein Upate auf eine aktuelle Firmware wird daher empfohlen.

## Wochenzeitprogramme
Wochenzeitprogramme dienen der automatischen Umschaltung zwischen Tagbetrieb (=Nennbetrieb, Sonne) und Nachtbetrieb (=Reduzierbetrieb, Mond).

Die Speicherung der Wochenzeitprogramme erfolgt blockweise je

* Regelkreis (Beispiel: Register 3000-3041=RK1),
* Wochentag (Beispiel: Register 3000-3005=RK1 Montag, 3006-3011=Dienstag)
* 4h-Periode (z.B. Register 3000=RK1 Montag 00:00-03:59, 3001=RK1 Montag 04:00-07:59).

Jeder Wochentag ist 6 Hauptperioden aufgeteilt, in denen im 15-Minuten-Takt geschaltet werden kann. Die Bits 2<sup>0</sup>...2 <sup>3</sup> entsprechen dabei der ersten Stunde, 2<sup>4</sup>...2<sup>7</sup> der zweiten, 2<sup>8</sup>...2<sup>11</sup> der dritten und 2<sup>12</sup>...2<sup>15</sup> der vierten.

> Zur Erinnerung: Modbus-Register haben eine Größe von 16 bit. Somit können darin 16 Zustände gespeichert werden.<br/>
Jede Schaltzeit der Trovis steht für 15 Minuten; 16 Zustände x je 15 Minuten = 240 Minuten = 4 Stunden.<br/>
Ein 24h-Tag erfordert somit 6 Register á 4 Stunden.<br/>
Eine komplette "Schaltwoche" für einen Regelkreis erfordert somit 7 Tage x 6 Register = 42 Register.

Innerhalb eines Zeitsteuerungs-Registers repräsentieren die einzelnen Bits von rechts nach links jeweils 15 Minuten Schaltzeit; jedes Nibble (Halbbyte) steht für eine komplette Stunde, jedes der 4 Bits dieses Nibbles für eine Viertelstunde:

* 0000 0000 0000 0000 = 0 = gesamter Zeitraum aus (z.B. 00:00-04:00),<br/>
* 0000 0000 0000 0001 = 1 = erste Viertelstunde an (z.B. 00:00-00:15),<br/>
* 0000 0000 0000 0010 = 2 = zweite Viertelstunde an (z.B. 00:15-00:30),<br/>
* 0000 0000 0000 0011 = 3 = erste halbe Stunde an (z.B. 00:00-00:30),<br/>
* 0000 0000 0000 1111 = 15 = erste Stunde an (z.B. 00:00-01:00),<br/>
* 1000 0000 0000 0000 = 32768 = letzte Viertelstunde an (z.B. 03:45-04:00),<br/>
* 1100 0000 0000 0000 = 49152 = letzte halbe Stunde an (z.B. 03:30-04:00),<br/>
* 1111 0000 0000 0000 = 61440 = letzte Stunde an (z.B. 03:00-04:00),<br/>
* 1111 1111 1111 1111 = 65535 = gesamter Zeitraum an (z.B. 00:00-04:00).

Hier der Versuch einer einfachen grafischen Darstellung:

![Trovis Zeitprogramm-1](https://user-images.githubusercontent.com/20954551/225389841-a24f7c54-034d-483d-9b49-3c564db6ae12.png)

Man kann sich das wie eine mechanische Zeitschaltuhr vorstellen, wie sie gern für Weihnachtsbaumbeleuchtungen oder Aquarien verwendet wird. Dort muss man in einem sich langsam drehenden 24h Tageskreis zum Einschalten auch einen kleinen Schaltnippel hereindrücken - dieser entspricht hier einem gesetzten Bit, nur dass die Reihenfolge umgekehrt ist (die Bitfolge wird von rechts nach links gelesen).

> Wichtig (1): Einen Zylus Aus->Ein->Aus bezeichnet man als Nutzungszeitintervall. Bei 6 Bytes pro Tag x 16 Bit = 96 Bit sind theoretisch 48 Nutzungszeitintervalle pro Tag möglich. Nach Auskunft von Samson sind aber Regler und Zubehör nur für maximal 3 Intervalle am Tag ausgelegt (selbst wenn mehr angezeigt werden können). Die korrekte Verarbeitung von mehr als 3 Nutzungsintervallen pro Tag könnte zwar funktionieren, ist aber nicht garantiert! (Erfahrungswerte sind willkommen!)

> Wichtig (2): Gemäß Handbuch im Abschnitt "Nutzungszeiten anpassen" gilt folgendes: Werden weniger als 3 Nutzungsintervalle für einen Tag erfasst, so muss ein zusätzliches 'Abschlussintervall' mit identischer Start- und Endzeit eingegeben werden.

## Feiertage

An Feiertagen gelten die für 'Sonntag' eingestellten Nutzungszeiten.

Maximal 20 einzelne Feiertage können als fortlaufene Liste in den Registern 3500...3519 hinterlegt werden. Die Liste gilt am ersten Register mit dem Wert '0' als beendet (die Verarbeitung wird abgebrochen); Einträge können jedoch mittels '9999' ungültig gemacht werden, ohne die Verarbeitung abzubrechen. Die Anzeige '99.99.' erfolgt dann aber auch am Regler.

## Ferienzeiträume

In Ferienzeiträumen läuft die Trovis dauerhaft mit den Einstellungen für den Reduzierbetrieb.

Maximal 10 Ferienzeiträume sind in 3520-3549 in jeweils 3 aufeinanderfolgenden Registern als 'Start, Stop, Regelkreise' speicherbar. Die zu steuernden Regelkreise sind dabei binär codiert (2<sup>0</sup>=1=HK1, 2<sup>1</sup>=2=HK2, 2<sup>2</sup>=4=HK3, 2<sup>3</sup>=8=WW). Der Wert '1' gilt somit für HK1, der Wert '6' für HK2+HK3, der Wert '11' für HK1+HK2+WW usw.

Auch Ferienzeiträume werden als Liste verarbeitet. Das erste Auftreten von '0' (egal ob als Datum oder Regelkreis) bricht somit die Verarbeitung ab. Von der Benutzung von '9999' wie bei Feiertagen rät Samson ab; sie scheint aber nicht explizit verboten zu sein. Zu beachen ist, dass beim Löschen eines Zeitraums alle 3 Register auf '0' gesetzt werden sollten.


***

--------------------- temporäre Liste bis zur Einarbeitung in _registers.py

Kurzname | ID | HR | Beschreibung<br/>
<br/>
ZeitHK1Mo00-04 | 2999 | 43000 | Zeitsteuerung HK1 Mo 00-04 | <br/>
ZeitHK1Mo04-08 | 3000 | 43001 | Zeitsteuerung HK1 Mo 04-08 | <br/>
ZeitHK1Mo08-12 | 3001 | 43002 | Zeitsteuerung HK1 Mo 08-12 | <br/>
ZeitHK1Mo12-16 | 3002 | 43003 | Zeitsteuerung HK1 Mo 12-16 | <br/>
ZeitHK1Mo16-20 | 3003 | 43004 | Zeitsteuerung HK1 Mo 16-20 | <br/>
ZeitHK1Mo20-00 | 3004 | 43005 | Zeitsteuerung HK1 Mo 20-00 | <br/>
ZeitHK1Di00-04 | 3005 | 43006 | Zeitsteuerung HK1 Di 00-04 | <br/>
ZeitHK1Di04-08 | 3006 | 43007 | Zeitsteuerung HK1 Di 04-08 | <br/>
ZeitHK1Di08-12 | 3007 | 43008 | Zeitsteuerung HK1 Di 08-12 | <br/>
ZeitHK1Di12-16 | 3008 | 43009 | Zeitsteuerung HK1 Di 12-16 | <br/>
ZeitHK1Di16-20 | 3009 | 43010 | Zeitsteuerung HK1 Di 16-20 | <br/>
ZeitHK1Di20-00 | 3010 | 43011 | Zeitsteuerung HK1 Di 20-00 | <br/>
ZeitHK1Mi00-04 | 3011 | 43012 | Zeitsteuerung HK1 Mi 00-04 | <br/>
ZeitHK1Mi04-08 | 3012 | 43013 | Zeitsteuerung HK1 Mi 04-08 | <br/>
ZeitHK1Mi08-12 | 3013 | 43014 | Zeitsteuerung HK1 Mi 08-12 | <br/>
ZeitHK1Mi12-16 | 3014 | 43015 | Zeitsteuerung HK1 Mi 12-16 | <br/>
ZeitHK1Mi16-20 | 3015 | 43016 | Zeitsteuerung HK1 Mi 16-20 | <br/>
ZeitHK1Mi20-00 | 3016 | 43017 | Zeitsteuerung HK1 Mi 20-00 | <br/>
ZeitHK1Do00-04 | 3017 | 43018 | Zeitsteuerung HK1 Do 00-04 | <br/>
ZeitHK1Do04-08 | 3018 | 43019 | Zeitsteuerung HK1 Do 04-08 | <br/>
ZeitHK1Do08-12 | 3019 | 43020 | Zeitsteuerung HK1 Do 08-12 | <br/>
ZeitHK1Do12-16 | 3020 | 43021 | Zeitsteuerung HK1 Do 12-16 | <br/>
ZeitHK1Do16-20 | 3021 | 43022 | Zeitsteuerung HK1 Do 16-20 | <br/>
ZeitHK1Do20-00 | 3022 | 43023 | Zeitsteuerung HK1 Do 20-00 | <br/>
ZeitHK1Fr00-04 | 3023 | 43024 | Zeitsteuerung HK1 Fr 00-04 | <br/>
ZeitHK1Fr04-08 | 3024 | 43025 | Zeitsteuerung HK1 Fr 04-08 | <br/>
ZeitHK1Fr08-12 | 3025 | 43026 | Zeitsteuerung HK1 Fr 08-12 | <br/>
ZeitHK1Fr12-16 | 3026 | 43027 | Zeitsteuerung HK1 Fr 12-16 | <br/>
ZeitHK1Fr16-20 | 3027 | 43028 | Zeitsteuerung HK1 Fr 16-20 | <br/>
ZeitHK1Fr20-00 | 3028 | 43029 | Zeitsteuerung HK1 Fr 20-00 | <br/>
ZeitHK1Sa00-04 | 3029 | 43030 | Zeitsteuerung HK1 Sa 00-04 | <br/>
ZeitHK1Sa04-08 | 3030 | 43031 | Zeitsteuerung HK1 Sa 04-08 | <br/>
ZeitHK1Sa08-12 | 3031 | 43032 | Zeitsteuerung HK1 Sa 08-12 | <br/>
ZeitHK1Sa12-16 | 3032 | 43033 | Zeitsteuerung HK1 Sa 12-16 | <br/>
ZeitHK1Sa16-20 | 3033 | 43034 | Zeitsteuerung HK1 Sa 16-20 | <br/>
ZeitHK1Sa20-00 | 3034 | 43035 | Zeitsteuerung HK1 Sa 20-00 | <br/>
ZeitHK1So00-04 | 3035 | 43036 | Zeitsteuerung HK1 So 00-04 | <br/>
ZeitHK1So04-08 | 3036 | 43037 | Zeitsteuerung HK1 So 04-08 | <br/>
ZeitHK1So08-12 | 3037 | 43038 | Zeitsteuerung HK1 So 08-12 | <br/>
ZeitHK1So12-16 | 3038 | 43039 | Zeitsteuerung HK1 So 12-16 | <br/>
ZeitHK1So16-20 | 3039 | 43040 | Zeitsteuerung HK1 So 16-20 | <br/>
ZeitHK1So20-00 | 3040 | 43041 | Zeitsteuerung HK1 So 20-00 | <br/>
ZeitHK2Mo00-04 | 3041 | 43042 | Zeitsteuerung HK2 Mo 00-04 | <br/>
ZeitHK2Mo04-08 | 3042 | 43043 | Zeitsteuerung HK2 Mo 04-08 | <br/>
ZeitHK2Mo08-12 | 3043 | 43044 | Zeitsteuerung HK2 Mo 08-12 | <br/>
ZeitHK2Mo12-16 | 3044 | 43045 | Zeitsteuerung HK2 Mo 12-16 | <br/>
ZeitHK2Mo16-20 | 3045 | 43046 | Zeitsteuerung HK2 Mo 16-20 | <br/>
ZeitHK2Mo20-00 | 3046 | 43047 | Zeitsteuerung HK2 Mo 20-00 | <br/>
ZeitHK2Di00-04 | 3047 | 43048 | Zeitsteuerung HK2 Di 00-04 | <br/>
ZeitHK2Di04-08 | 3048 | 43049 | Zeitsteuerung HK2 Di 04-08 | <br/>
ZeitHK2Di08-12 | 3049 | 43050 | Zeitsteuerung HK2 Di 08-12 | <br/>
ZeitHK2Di12-16 | 3050 | 43051 | Zeitsteuerung HK2 Di 12-16 | <br/>
ZeitHK2Di16-20 | 3051 | 43052 | Zeitsteuerung HK2 Di 16-20 | <br/>
ZeitHK2Di20-00 | 3052 | 43053 | Zeitsteuerung HK2 Di 20-00 | <br/>
ZeitHK2Mi00-04 | 3053 | 43054 | Zeitsteuerung HK2 Mi 00-04 | <br/>
ZeitHK2Mi04-08 | 3054 | 43055 | Zeitsteuerung HK2 Mi 04-08 | <br/>
ZeitHK2Mi08-12 | 3055 | 43056 | Zeitsteuerung HK2 Mi 08-12 | <br/>
ZeitHK2Mi12-16 | 3056 | 43057 | Zeitsteuerung HK2 Mi 12-16 | <br/>
ZeitHK2Mi16-20 | 3057 | 43058 | Zeitsteuerung HK2 Mi 16-20 | <br/>
ZeitHK2Mi20-00 | 3058 | 43059 | Zeitsteuerung HK2 Mi 20-00 | <br/>
ZeitHK2Do00-04 | 3059 | 43060 | Zeitsteuerung HK2 Do 00-04 | <br/>
ZeitHK2Do04-08 | 3060 | 43061 | Zeitsteuerung HK2 Do 04-08 | <br/>
ZeitHK2Do08-12 | 3061 | 43062 | Zeitsteuerung HK2 Do 08-12 | <br/>
ZeitHK2Do12-16 | 3062 | 43063 | Zeitsteuerung HK2 Do 12-16 | <br/>
ZeitHK2Do16-20 | 3063 | 43064 | Zeitsteuerung HK2 Do 16-20 | <br/>
ZeitHK2Do20-00 | 3064 | 43065 | Zeitsteuerung HK2 Do 20-00 | <br/>
ZeitHK2Fr00-04 | 3065 | 43066 | Zeitsteuerung HK2 Fr 00-04 | <br/>
ZeitHK2Fr04-08 | 3066 | 43067 | Zeitsteuerung HK2 Fr 04-08 | <br/>
ZeitHK2Fr08-12 | 3067 | 43068 | Zeitsteuerung HK2 Fr 08-12 | <br/>
ZeitHK2Fr12-16 | 3068 | 43069 | Zeitsteuerung HK2 Fr 12-16 | <br/>
ZeitHK2Fr16-20 | 3069 | 43070 | Zeitsteuerung HK2 Fr 16-20 | <br/>
ZeitHK2Fr20-00 | 3070 | 43071 | Zeitsteuerung HK2 Fr 20-00 | <br/>
ZeitHK2Sa00-04 | 3071 | 43072 | Zeitsteuerung HK2 Sa 00-04 | <br/>
ZeitHK2Sa04-08 | 3072 | 43073 | Zeitsteuerung HK2 Sa 04-08 | <br/>
ZeitHK2Sa08-12 | 3073 | 43074 | Zeitsteuerung HK2 Sa 08-12 | <br/>
ZeitHK2Sa12-16 | 3074 | 43075 | Zeitsteuerung HK2 Sa 12-16 | <br/>
ZeitHK2Sa16-20 | 3075 | 43076 | Zeitsteuerung HK2 Sa 16-20 | <br/>
ZeitHK2Sa20-00 | 3076 | 43077 | Zeitsteuerung HK2 Sa 20-00 | <br/>
ZeitHK2So00-04 | 3077 | 43078 | Zeitsteuerung HK2 So 00-04 | <br/>
ZeitHK2So04-08 | 3078 | 43079 | Zeitsteuerung HK2 So 04-08 | <br/>
ZeitHK2So08-12 | 3079 | 43080 | Zeitsteuerung HK2 So 08-12 | <br/>
ZeitHK2So12-16 | 3080 | 43081 | Zeitsteuerung HK2 So 12-16 | <br/>
ZeitHK2So16-20 | 3081 | 43082 | Zeitsteuerung HK2 So 16-20 | <br/>
ZeitHK2So20-00 | 3082 | 43083 | Zeitsteuerung HK2 So 20-00 | <br/>
ZeitHK3Mo00-04 | 3083 | 43084 | Zeitsteuerung HK3 Mo 00-04 | <br/>
ZeitHK3Mo04-08 | 3084 | 43085 | Zeitsteuerung HK3 Mo 04-08 | <br/>
ZeitHK3Mo08-12 | 3085 | 43086 | Zeitsteuerung HK3 Mo 08-12 | <br/>
ZeitHK3Mo12-16 | 3086 | 43087 | Zeitsteuerung HK3 Mo 12-16 | <br/>
ZeitHK3Mo16-20 | 3087 | 43088 | Zeitsteuerung HK3 Mo 16-20 | <br/>
ZeitHK3Mo20-00 | 3088 | 43089 | Zeitsteuerung HK3 Mo 20-00 | <br/>
ZeitHK3Di00-04 | 3089 | 43090 | Zeitsteuerung HK3 Di 00-04 | <br/>
ZeitHK3Di04-08 | 3090 | 43091 | Zeitsteuerung HK3 Di 04-08 | <br/>
ZeitHK3Di08-12 | 3091 | 43092 | Zeitsteuerung HK3 Di 08-12 | <br/>
ZeitHK3Di12-16 | 3092 | 43093 | Zeitsteuerung HK3 Di 12-16 | <br/>
ZeitHK3Di16-20 | 3093 | 43094 | Zeitsteuerung HK3 Di 16-20 | <br/>
ZeitHK3Di20-00 | 3094 | 43095 | Zeitsteuerung HK3 Di 20-00 | <br/>
ZeitHK3Mi00-04 | 3095 | 43096 | Zeitsteuerung HK3 Mi 00-04 | <br/>
ZeitHK3Mi04-08 | 3096 | 43097 | Zeitsteuerung HK3 Mi 04-08 | <br/>
ZeitHK3Mi08-12 | 3097 | 43098 | Zeitsteuerung HK3 Mi 08-12 | <br/>
ZeitHK3Mi12-16 | 3098 | 43099 | Zeitsteuerung HK3 Mi 12-16 | <br/>
ZeitHK3Mi16-20 | 3099 | 43100 | Zeitsteuerung HK3 Mi 16-20 | <br/>
ZeitHK3Mi20-00 | 3100 | 43101 | Zeitsteuerung HK3 Mi 20-00 | <br/>
ZeitHK3Do00-04 | 3101 | 43102 | Zeitsteuerung HK3 Do 00-04 | <br/>
ZeitHK3Do04-08 | 3102 | 43103 | Zeitsteuerung HK3 Do 04-08 | <br/>
ZeitHK3Do08-12 | 3103 | 43104 | Zeitsteuerung HK3 Do 08-12 | <br/>
ZeitHK3Do12-16 | 3104 | 43105 | Zeitsteuerung HK3 Do 12-16 | <br/>
ZeitHK3Do16-20 | 3105 | 43106 | Zeitsteuerung HK3 Do 16-20 | <br/>
ZeitHK3Do20-00 | 3106 | 43107 | Zeitsteuerung HK3 Do 20-00 | <br/>
ZeitHK3Fr00-04 | 3107 | 43108 | Zeitsteuerung HK3 Fr 00-04 | <br/>
ZeitHK3Fr04-08 | 3108 | 43109 | Zeitsteuerung HK3 Fr 04-08 | <br/>
ZeitHK3Fr08-12 | 3109 | 43110 | Zeitsteuerung HK3 Fr 08-12 | <br/>
ZeitHK3Fr12-16 | 3110 | 43111 | Zeitsteuerung HK3 Fr 12-16 | <br/>
ZeitHK3Fr16-20 | 3111 | 43112 | Zeitsteuerung HK3 Fr 16-20 | <br/>
ZeitHK3Fr20-00 | 3112 | 43113 | Zeitsteuerung HK3 Fr 20-00 | <br/>
ZeitHK3Sa00-04 | 3113 | 43114 | Zeitsteuerung HK3 Sa 00-04 | <br/>
ZeitHK3Sa04-08 | 3114 | 43115 | Zeitsteuerung HK3 Sa 04-08 | <br/>
ZeitHK3Sa08-12 | 3115 | 43116 | Zeitsteuerung HK3 Sa 08-12 | <br/>
ZeitHK3Sa12-16 | 3116 | 43117 | Zeitsteuerung HK3 Sa 12-16 | <br/>
ZeitHK3Sa16-20 | 3117 | 43118 | Zeitsteuerung HK3 Sa 16-20 | <br/>
ZeitHK3Sa20-00 | 3118 | 43119 | Zeitsteuerung HK3 Sa 20-00 | <br/>
ZeitHK3So00-04 | 3119 | 43120 | Zeitsteuerung HK3 So 00-04 | <br/>
ZeitHK3So04-08 | 3120 | 43121 | Zeitsteuerung HK3 So 04-08 | <br/>
ZeitHK3So08-12 | 3121 | 43122 | Zeitsteuerung HK3 So 08-12 | <br/>
ZeitHK3So12-16 | 3122 | 43123 | Zeitsteuerung HK3 So 12-16 | <br/>
ZeitHK3So16-20 | 3123 | 43124 | Zeitsteuerung HK3 So 16-20 | <br/>
ZeitHK3So20-00 | 3124 | 43125 | Zeitsteuerung HK3 So 20-00 | <br/>
ZeitWWMo00-04 | 3125 | 43126 | Zeitsteuerung WW Mo 00-04 | <br/>
ZeitWWMo04-08 | 3126 | 43127 | Zeitsteuerung WW Mo 04-08 | <br/>
ZeitWWMo08-12 | 3127 | 43128 | Zeitsteuerung WW Mo 08-12 | <br/>
ZeitWWMo12-16 | 3128 | 43129 | Zeitsteuerung WW Mo 12-16 | <br/>
ZeitWWMo16-20 | 3129 | 43130 | Zeitsteuerung WW Mo 16-20 | <br/>
ZeitWWMo20-00 | 3130 | 43131 | Zeitsteuerung WW Mo 20-00 | <br/>
ZeitWWDi00-04 | 3131 | 43132 | Zeitsteuerung WW Di 00-04 | <br/>
ZeitWWDi04-08 | 3132 | 43133 | Zeitsteuerung WW Di 04-08 | <br/>
ZeitWWDi08-12 | 3133 | 43134 | Zeitsteuerung WW Di 08-12 | <br/>
ZeitWWDi12-16 | 3134 | 43135 | Zeitsteuerung WW Di 12-16 | <br/>
ZeitWWDi16-20 | 3135 | 43136 | Zeitsteuerung WW Di 16-20 | <br/>
ZeitWWDi20-00 | 3136 | 43137 | Zeitsteuerung WW Di 20-00 | <br/>
ZeitWWMi00-04 | 3137 | 43138 | Zeitsteuerung WW Mi 00-04 | <br/>
ZeitWWMi04-08 | 3138 | 43139 | Zeitsteuerung WW Mi 04-08 | <br/>
ZeitWWMi08-12 | 3139 | 43140 | Zeitsteuerung WW Mi 08-12 | <br/>
ZeitWWMi12-16 | 3140 | 43141 | Zeitsteuerung WW Mi 12-16 | <br/>
ZeitWWMi16-20 | 3141 | 43142 | Zeitsteuerung WW Mi 16-20 | <br/>
ZeitWWMi20-00 | 3142 | 43143 | Zeitsteuerung WW Mi 20-00 | <br/>
ZeitWWDo00-04 | 3143 | 43144 | Zeitsteuerung WW Do 00-04 | <br/>
ZeitWWDo04-08 | 3144 | 43145 | Zeitsteuerung WW Do 04-08 | <br/>
ZeitWWDo08-12 | 3145 | 43146 | Zeitsteuerung WW Do 08-12 | <br/>
ZeitWWDo12-16 | 3146 | 43147 | Zeitsteuerung WW Do 12-16 | <br/>
ZeitWWDo16-20 | 3147 | 43148 | Zeitsteuerung WW Do 16-20 | <br/>
ZeitWWDo20-00 | 3148 | 43149 | Zeitsteuerung WW Do 20-00 | <br/>
ZeitWWFr00-04 | 3149 | 43150 | Zeitsteuerung WW Fr 00-04 | <br/>
ZeitWWFr04-08 | 3150 | 43151 | Zeitsteuerung WW Fr 04-08 | <br/>
ZeitWWFr08-12 | 3151 | 43152 | Zeitsteuerung WW Fr 08-12 | <br/>
ZeitWWFr12-16 | 3152 | 43153 | Zeitsteuerung WW Fr 12-16 | <br/>
ZeitWWFr16-20 | 3153 | 43154 | Zeitsteuerung WW Fr 16-20 | <br/>
ZeitWWFr20-00 | 3154 | 43155 | Zeitsteuerung WW Fr 20-00 | <br/>
ZeitWWSa00-04 | 3155 | 43156 | Zeitsteuerung WW Sa 00-04 | <br/>
ZeitWWSa04-08 | 3156 | 43157 | Zeitsteuerung WW Sa 04-08 | <br/>
ZeitWWSa08-12 | 3157 | 43158 | Zeitsteuerung WW Sa 08-12 | <br/>
ZeitWWSa12-16 | 3158 | 43159 | Zeitsteuerung WW Sa 12-16 | <br/>
ZeitWWSa16-20 | 3159 | 43160 | Zeitsteuerung WW Sa 16-20 | <br/>
ZeitWWSa20-00 | 3160 | 43161 | Zeitsteuerung WW Sa 20-00 | <br/>
ZeitWWSo00-04 | 3161 | 43162 | Zeitsteuerung WW So 00-04 | <br/>
ZeitWWSo04-08 | 3162 | 43163 | Zeitsteuerung WW So 04-08 | <br/>
ZeitWWSo08-12 | 3163 | 43164 | Zeitsteuerung WW So 08-12 | <br/>
ZeitWWSo12-16 | 3164 | 43165 | Zeitsteuerung WW So 12-16 | <br/>
ZeitWWSo16-20 | 3165 | 43166 | Zeitsteuerung WW So 16-20 | <br/>
ZeitWWSo20-00 | 3166 | 43167 | Zeitsteuerung WW So 20-00 | <br/>
ZeitZPMo00-04 | 3167 | 43168 | Zeitsteuerung ZP Mo 00-04 | <br/>
ZeitZPMo04-08 | 3168 | 43169 | Zeitsteuerung ZP Mo 04-08 | <br/>
ZeitZPMo08-12 | 3169 | 43170 | Zeitsteuerung ZP Mo 08-12 | <br/>
ZeitZPMo12-16 | 3170 | 43171 | Zeitsteuerung ZP Mo 12-16 | <br/>
ZeitZPMo16-20 | 3171 | 43172 | Zeitsteuerung ZP Mo 16-20 | <br/>
ZeitZPMo20-00 | 3172 | 43173 | Zeitsteuerung ZP Mo 20-00 | <br/>
ZeitZPDi00-04 | 3173 | 43174 | Zeitsteuerung ZP Di 00-04 | <br/>
ZeitZPDi04-08 | 3174 | 43175 | Zeitsteuerung ZP Di 04-08 | <br/>
ZeitZPDi08-12 | 3175 | 43176 | Zeitsteuerung ZP Di 08-12 | <br/>
ZeitZPDi12-16 | 3176 | 43177 | Zeitsteuerung ZP Di 12-16 | <br/>
ZeitZPDi16-20 | 3177 | 43178 | Zeitsteuerung ZP Di 16-20 | <br/>
ZeitZPDi20-00 | 3178 | 43179 | Zeitsteuerung ZP Di 20-00 | <br/>
ZeitZPMi00-04 | 3179 | 43180 | Zeitsteuerung ZP Mi 00-04 | <br/>
ZeitZPMi04-08 | 3180 | 43181 | Zeitsteuerung ZP Mi 04-08 | <br/>
ZeitZPMi08-12 | 3181 | 43182 | Zeitsteuerung ZP Mi 08-12 | <br/>
ZeitZPMi12-16 | 3182 | 43183 | Zeitsteuerung ZP Mi 12-16 | <br/>
ZeitZPMi16-20 | 3183 | 43184 | Zeitsteuerung ZP Mi 16-20 | <br/>
ZeitZPMi20-00 | 3184 | 43185 | Zeitsteuerung ZP Mi 20-00 | <br/>
ZeitZPDo00-04 | 3185 | 43186 | Zeitsteuerung ZP Do 00-04 | <br/>
ZeitZPDo04-08 | 3186 | 43187 | Zeitsteuerung ZP Do 04-08 | <br/>
ZeitZPDo08-12 | 3187 | 43188 | Zeitsteuerung ZP Do 08-12 | <br/>
ZeitZPDo12-16 | 3188 | 43189 | Zeitsteuerung ZP Do 12-16 | <br/>
ZeitZPDo16-20 | 3189 | 43190 | Zeitsteuerung ZP Do 16-20 | <br/>
ZeitZPDo20-00 | 3190 | 43191 | Zeitsteuerung ZP Do 20-00 | <br/>
ZeitZPFr00-04 | 3191 | 43192 | Zeitsteuerung ZP Fr 00-04 | <br/>
ZeitZPFr04-08 | 3192 | 43193 | Zeitsteuerung ZP Fr 04-08 | <br/>
ZeitZPFr08-12 | 3193 | 43194 | Zeitsteuerung ZP Fr 08-12 | <br/>
ZeitZPFr12-16 | 3194 | 43195 | Zeitsteuerung ZP Fr 12-16 | <br/>
ZeitZPFr16-20 | 3195 | 43196 | Zeitsteuerung ZP Fr 16-20 | <br/>
ZeitZPFr20-00 | 3196 | 43197 | Zeitsteuerung ZP Fr 20-00 | <br/>
ZeitZPSa00-04 | 3197 | 43198 | Zeitsteuerung ZP Sa 00-04 | <br/>
ZeitZPSa04-08 | 3198 | 43199 | Zeitsteuerung ZP Sa 04-08 | <br/>
ZeitZPSa08-12 | 3199 | 43200 | Zeitsteuerung ZP Sa 08-12 | <br/>
ZeitZPSa12-16 | 3200 | 43201 | Zeitsteuerung ZP Sa 12-16 | <br/>
ZeitZPSa16-20 | 3201 | 43202 | Zeitsteuerung ZP Sa 16-20 | <br/>
ZeitZPSa20-00 | 3202 | 43203 | Zeitsteuerung ZP Sa 20-00 | <br/>
ZeitZPSo00-04 | 3203 | 43204 | Zeitsteuerung ZP So 00-04 | <br/>
ZeitZPSo04-08 | 3204 | 43205 | Zeitsteuerung ZP So 04-08 | <br/>
ZeitZPSo08-12 | 3205 | 43206 | Zeitsteuerung ZP So 08-12 | <br/>
ZeitZPSo12-16 | 3206 | 43207 | Zeitsteuerung ZP So 12-16 | <br/>
ZeitZPSo16-20 | 3207 | 43208 | Zeitsteuerung ZP So 16-20 | <br/>
ZeitZPSo20-00 | 3208 | 43209 | Zeitsteuerung ZP So 20-00 | <br/>
ZeitMBusMo00-04 | 3209 | 43210 | Zeitsteuerung MBus Mo 00-04 | <br/>
ZeitMBusMo04-08 | 3210 | 43211 | Zeitsteuerung MBus Mo 04-08 | <br/>
ZeitMBusMo08-12 | 3211 | 43212 | Zeitsteuerung MBus Mo 08-12 | <br/>
ZeitMBusMo12-16 | 3212 | 43213 | Zeitsteuerung MBus Mo 12-16 | <br/>
ZeitMBusMo16-20 | 3213 | 43214 | Zeitsteuerung MBus Mo 16-20 | <br/>
ZeitMBusMo20-00 | 3214 | 43215 | Zeitsteuerung MBus Mo 20-00 | <br/>
ZeitMBusDi00-04 | 3215 | 43216 | Zeitsteuerung MBus Di 00-04 | <br/>
ZeitMBusDi04-08 | 3216 | 43217 | Zeitsteuerung MBus Di 04-08 | <br/>
ZeitMBusDi08-12 | 3217 | 43218 | Zeitsteuerung MBus Di 08-12 | <br/>
ZeitMBusDi12-16 | 3218 | 43219 | Zeitsteuerung MBus Di 12-16 | <br/>
ZeitMBusDi16-20 | 3219 | 43220 | Zeitsteuerung MBus Di 16-20 | <br/>
ZeitMBusDi20-00 | 3220 | 43221 | Zeitsteuerung MBus Di 20-00 | <br/>
ZeitMBusMi00-04 | 3221 | 43222 | Zeitsteuerung MBus Mi 00-04 | <br/>
ZeitMBusMi04-08 | 3222 | 43223 | Zeitsteuerung MBus Mi 04-08 | <br/>
ZeitMBusMi08-12 | 3223 | 43224 | Zeitsteuerung MBus Mi 08-12 | <br/>
ZeitMBusMi12-16 | 3224 | 43225 | Zeitsteuerung MBus Mi 12-16 | <br/>
ZeitMBusMi16-20 | 3225 | 43226 | Zeitsteuerung MBus Mi 16-20 | <br/>
ZeitMBusMi20-00 | 3226 | 43227 | Zeitsteuerung MBus Mi 20-00 | <br/>
ZeitMBusDo00-04 | 3227 | 43228 | Zeitsteuerung MBus Do 00-04 | <br/>
ZeitMBusDo04-08 | 3228 | 43229 | Zeitsteuerung MBus Do 04-08 | <br/>
ZeitMBusDo08-12 | 3229 | 43230 | Zeitsteuerung MBus Do 08-12 | <br/>
ZeitMBusDo12-16 | 3230 | 43231 | Zeitsteuerung MBus Do 12-16 | <br/>
ZeitMBusDo16-20 | 3231 | 43232 | Zeitsteuerung MBus Do 16-20 | <br/>
ZeitMBusDo20-00 | 3232 | 43233 | Zeitsteuerung MBus Do 20-00 | <br/>
ZeitMBusFr00-04 | 3233 | 43234 | Zeitsteuerung MBus Fr 00-04 | <br/>
ZeitMBusFr04-08 | 3234 | 43235 | Zeitsteuerung MBus Fr 04-08 | <br/>
ZeitMBusFr08-12 | 3235 | 43236 | Zeitsteuerung MBus Fr 08-12 | <br/>
ZeitMBusFr12-16 | 3236 | 43237 | Zeitsteuerung MBus Fr 12-16 | <br/>
ZeitMBusFr16-20 | 3237 | 43238 | Zeitsteuerung MBus Fr 16-20 | <br/>
ZeitMBusFr20-00 | 3238 | 43239 | Zeitsteuerung MBus Fr 20-00 | <br/>
ZeitMBusSa00-04 | 3239 | 43240 | Zeitsteuerung MBus Sa 00-04 | <br/>
ZeitMBusSa04-08 | 3240 | 43241 | Zeitsteuerung MBus Sa 04-08 | <br/>
ZeitMBusSa08-12 | 3241 | 43242 | Zeitsteuerung MBus Sa 08-12 | <br/>
ZeitMBusSa12-16 | 3242 | 43243 | Zeitsteuerung MBus Sa 12-16 | <br/>
ZeitMBusSa16-20 | 3243 | 43244 | Zeitsteuerung MBus Sa 16-20 | <br/>
ZeitMBusSa20-00 | 3244 | 43245 | Zeitsteuerung MBus Sa 20-00 | <br/>
ZeitMBusSo00-04 | 3245 | 43246 | Zeitsteuerung MBus So 00-04 | <br/>
ZeitMBusSo04-08 | 3246 | 43247 | Zeitsteuerung MBus So 04-08 | <br/>
ZeitMBusSo08-12 | 3247 | 43248 | Zeitsteuerung MBus So 08-12 | <br/>
ZeitMBusSo12-16 | 3248 | 43249 | Zeitsteuerung MBus So 12-16 | <br/>
ZeitMBusSo16-20 | 3249 | 43250 | Zeitsteuerung MBus So 16-20 | <br/>
ZeitMBusSo20-00 | 3250 | 43251 | Zeitsteuerung MBus So 20-00 | <br/>
ZeitHK11Mo00-04 | 3251 | 43252 | Zeitsteuerung HK11 Mo 00-04 | <br/>
ZeitHK11Mo04-08 | 3252 | 43253 | Zeitsteuerung HK11 Mo 04-08 | <br/>
ZeitHK11Mo08-12 | 3253 | 43254 | Zeitsteuerung HK11 Mo 08-12 | <br/>
ZeitHK11Mo12-16 | 3254 | 43255 | Zeitsteuerung HK11 Mo 12-16 | <br/>
ZeitHK11Mo16-20 | 3255 | 43256 | Zeitsteuerung HK11 Mo 16-20 | <br/>
ZeitHK11Mo20-00 | 3256 | 43257 | Zeitsteuerung HK11 Mo 20-00 | <br/>
ZeitHK11Di00-04 | 3257 | 43258 | Zeitsteuerung HK11 Di 00-04 | <br/>
ZeitHK11Di04-08 | 3258 | 43259 | Zeitsteuerung HK11 Di 04-08 | <br/>
ZeitHK11Di08-12 | 3259 | 43260 | Zeitsteuerung HK11 Di 08-12 | <br/>
ZeitHK11Di12-16 | 3260 | 43261 | Zeitsteuerung HK11 Di 12-16 | <br/>
ZeitHK11Di16-20 | 3261 | 43262 | Zeitsteuerung HK11 Di 16-20 | <br/>
ZeitHK11Di20-00 | 3262 | 43263 | Zeitsteuerung HK11 Di 20-00 | <br/>
ZeitHK11Mi00-04 | 3263 | 43264 | Zeitsteuerung HK11 Mi 00-04 | <br/>
ZeitHK11Mi04-08 | 3264 | 43265 | Zeitsteuerung HK11 Mi 04-08 | <br/>
ZeitHK11Mi08-12 | 3265 | 43266 | Zeitsteuerung HK11 Mi 08-12 | <br/>
ZeitHK11Mi12-16 | 3266 | 43267 | Zeitsteuerung HK11 Mi 12-16 | <br/>
ZeitHK11Mi16-20 | 3267 | 43268 | Zeitsteuerung HK11 Mi 16-20 | <br/>
ZeitHK11Mi20-00 | 3268 | 43269 | Zeitsteuerung HK11 Mi 20-00 | <br/>
ZeitHK11Do00-04 | 3269 | 43270 | Zeitsteuerung HK11 Do 00-04 | <br/>
ZeitHK11Do04-08 | 3270 | 43271 | Zeitsteuerung HK11 Do 04-08 | <br/>
ZeitHK11Do08-12 | 3271 | 43272 | Zeitsteuerung HK11 Do 08-12 | <br/>
ZeitHK11Do12-16 | 3272 | 43273 | Zeitsteuerung HK11 Do 12-16 | <br/>
ZeitHK11Do16-20 | 3273 | 43274 | Zeitsteuerung HK11 Do 16-20 | <br/>
ZeitHK11Do20-00 | 3274 | 43275 | Zeitsteuerung HK11 Do 20-00 | <br/>
ZeitHK11Fr00-04 | 3275 | 43276 | Zeitsteuerung HK11 Fr 00-04 | <br/>
ZeitHK11Fr04-08 | 3276 | 43277 | Zeitsteuerung HK11 Fr 04-08 | <br/>
ZeitHK11Fr08-12 | 3277 | 43278 | Zeitsteuerung HK11 Fr 08-12 | <br/>
ZeitHK11Fr12-16 | 3278 | 43279 | Zeitsteuerung HK11 Fr 12-16 | <br/>
ZeitHK11Fr16-20 | 3279 | 43280 | Zeitsteuerung HK11 Fr 16-20 | <br/>
ZeitHK11Fr20-00 | 3280 | 43281 | Zeitsteuerung HK11 Fr 20-00 | <br/>
ZeitHK11Sa00-04 | 3281 | 43282 | Zeitsteuerung HK11 Sa 00-04 | <br/>
ZeitHK11Sa04-08 | 3282 | 43283 | Zeitsteuerung HK11 Sa 04-08 | <br/>
ZeitHK11Sa08-12 | 3283 | 43284 | Zeitsteuerung HK11 Sa 08-12 | <br/>
ZeitHK11Sa12-16 | 3284 | 43285 | Zeitsteuerung HK11 Sa 12-16 | <br/>
ZeitHK11Sa16-20 | 3285 | 43286 | Zeitsteuerung HK11 Sa 16-20 | <br/>
ZeitHK11Sa20-00 | 3286 | 43287 | Zeitsteuerung HK11 Sa 20-00 | <br/>
ZeitHK11So00-04 | 3287 | 43288 | Zeitsteuerung HK11 So 00-04 | <br/>
ZeitHK11So04-08 | 3288 | 43289 | Zeitsteuerung HK11 So 04-08 | <br/>
ZeitHK11So08-12 | 3289 | 43290 | Zeitsteuerung HK11 So 08-12 | <br/>
ZeitHK11So12-16 | 3290 | 43291 | Zeitsteuerung HK11 So 12-16 | <br/>
ZeitHK11So16-20 | 3291 | 43292 | Zeitsteuerung HK11 So 16-20 | <br/>
ZeitHK11So20-00 | 3292 | 43293 | Zeitsteuerung HK11 So 20-00 | <br/>
ZeitHK12Mo00-04 | 3293 | 43294 | Zeitsteuerung HK12 Mo 00-04 | <br/>
ZeitHK12Mo04-08 | 3294 | 43295 | Zeitsteuerung HK12 Mo 04-08 | <br/>
ZeitHK12Mo08-12 | 3295 | 43296 | Zeitsteuerung HK12 Mo 08-12 | <br/>
ZeitHK12Mo12-16 | 3296 | 43297 | Zeitsteuerung HK12 Mo 12-16 | <br/>
ZeitHK12Mo16-20 | 3297 | 43298 | Zeitsteuerung HK12 Mo 16-20 | <br/>
ZeitHK12Mo20-00 | 3298 | 43299 | Zeitsteuerung HK12 Mo 20-00 | <br/>
ZeitHK12Di00-04 | 3299 | 43300 | Zeitsteuerung HK12 Di 00-04 | <br/>
ZeitHK12Di04-08 | 3300 | 43301 | Zeitsteuerung HK12 Di 04-08 | <br/>
ZeitHK12Di08-12 | 3301 | 43302 | Zeitsteuerung HK12 Di 08-12 | <br/>
ZeitHK12Di12-16 | 3302 | 43303 | Zeitsteuerung HK12 Di 12-16 | <br/>
ZeitHK12Di16-20 | 3303 | 43304 | Zeitsteuerung HK12 Di 16-20 | <br/>
ZeitHK12Di20-00 | 3304 | 43305 | Zeitsteuerung HK12 Di 20-00 | <br/>
ZeitHK12Mi00-04 | 3305 | 43306 | Zeitsteuerung HK12 Mi 00-04 | <br/>
ZeitHK12Mi04-08 | 3306 | 43307 | Zeitsteuerung HK12 Mi 04-08 | <br/>
ZeitHK12Mi08-12 | 3307 | 43308 | Zeitsteuerung HK12 Mi 08-12 | <br/>
ZeitHK12Mi12-16 | 3308 | 43309 | Zeitsteuerung HK12 Mi 12-16 | <br/>
ZeitHK12Mi16-20 | 3309 | 43310 | Zeitsteuerung HK12 Mi 16-20 | <br/>
ZeitHK12Mi20-00 | 3310 | 43311 | Zeitsteuerung HK12 Mi 20-00 | <br/>
ZeitHK12Do00-04 | 3311 | 43312 | Zeitsteuerung HK12 Do 00-04 | <br/>
ZeitHK12Do04-08 | 3312 | 43313 | Zeitsteuerung HK12 Do 04-08 | <br/>
ZeitHK12Do08-12 | 3313 | 43314 | Zeitsteuerung HK12 Do 08-12 | <br/>
ZeitHK12Do12-16 | 3314 | 43315 | Zeitsteuerung HK12 Do 12-16 | <br/>
ZeitHK12Do16-20 | 3315 | 43316 | Zeitsteuerung HK12 Do 16-20 | <br/>
ZeitHK12Do20-00 | 3316 | 43317 | Zeitsteuerung HK12 Do 20-00 | <br/>
ZeitHK12Fr00-04 | 3317 | 43318 | Zeitsteuerung HK12 Fr 00-04 | <br/>
ZeitHK12Fr04-08 | 3318 | 43319 | Zeitsteuerung HK12 Fr 04-08 | <br/>
ZeitHK12Fr08-12 | 3319 | 43320 | Zeitsteuerung HK12 Fr 08-12 | <br/>
ZeitHK12Fr12-16 | 3320 | 43321 | Zeitsteuerung HK12 Fr 12-16 | <br/>
ZeitHK12Fr16-20 | 3321 | 43322 | Zeitsteuerung HK12 Fr 16-20 | <br/>
ZeitHK12Fr20-00 | 3322 | 43323 | Zeitsteuerung HK12 Fr 20-00 | <br/>
ZeitHK12Sa00-04 | 3323 | 43324 | Zeitsteuerung HK12 Sa 00-04 | <br/>
ZeitHK12Sa04-08 | 3324 | 43325 | Zeitsteuerung HK12 Sa 04-08 | <br/>
ZeitHK12Sa08-12 | 3325 | 43326 | Zeitsteuerung HK12 Sa 08-12 | <br/>
ZeitHK12Sa12-16 | 3326 | 43327 | Zeitsteuerung HK12 Sa 12-16 | <br/>
ZeitHK12Sa16-20 | 3327 | 43328 | Zeitsteuerung HK12 Sa 16-20 | <br/>
ZeitHK12Sa20-00 | 3328 | 43329 | Zeitsteuerung HK12 Sa 20-00 | <br/>
ZeitHK12So00-04 | 3329 | 43330 | Zeitsteuerung HK12 So 00-04 | <br/>
ZeitHK12So04-08 | 3330 | 43331 | Zeitsteuerung HK12 So 04-08 | <br/>
ZeitHK12So08-12 | 3331 | 43332 | Zeitsteuerung HK12 So 08-12 | <br/>
ZeitHK12So12-16 | 3332 | 43333 | Zeitsteuerung HK12 So 12-16 | <br/>
ZeitHK12So16-20 | 3333 | 43334 | Zeitsteuerung HK12 So 16-20 | <br/>
ZeitHK12So20-00 | 3334 | 43335 | Zeitsteuerung HK12 So 20-00 | <br/>
ZeitHK13Mo00-04 | 3335 | 43336 | Zeitsteuerung HK13 Mo 00-04 | <br/>
ZeitHK13Mo04-08 | 3336 | 43337 | Zeitsteuerung HK13 Mo 04-08 | <br/>
ZeitHK13Mo08-12 | 3337 | 43338 | Zeitsteuerung HK13 Mo 08-12 | <br/>
ZeitHK13Mo12-16 | 3338 | 43339 | Zeitsteuerung HK13 Mo 12-16 | <br/>
ZeitHK13Mo16-20 | 3339 | 43340 | Zeitsteuerung HK13 Mo 16-20 | <br/>
ZeitHK13Mo20-00 | 3340 | 43341 | Zeitsteuerung HK13 Mo 20-00 | <br/>
ZeitHK13Di00-04 | 3341 | 43342 | Zeitsteuerung HK13 Di 00-04 | <br/>
ZeitHK13Di04-08 | 3342 | 43343 | Zeitsteuerung HK13 Di 04-08 | <br/>
ZeitHK13Di08-12 | 3343 | 43344 | Zeitsteuerung HK13 Di 08-12 | <br/>
ZeitHK13Di12-16 | 3344 | 43345 | Zeitsteuerung HK13 Di 12-16 | <br/>
ZeitHK13Di16-20 | 3345 | 43346 | Zeitsteuerung HK13 Di 16-20 | <br/>
ZeitHK13Di20-00 | 3346 | 43347 | Zeitsteuerung HK13 Di 20-00 | <br/>
ZeitHK13Mi00-04 | 3347 | 43348 | Zeitsteuerung HK13 Mi 00-04 | <br/>
ZeitHK13Mi04-08 | 3348 | 43349 | Zeitsteuerung HK13 Mi 04-08 | <br/>
ZeitHK13Mi08-12 | 3349 | 43350 | Zeitsteuerung HK13 Mi 08-12 | <br/>
ZeitHK13Mi12-16 | 3350 | 43351 | Zeitsteuerung HK13 Mi 12-16 | <br/>
ZeitHK13Mi16-20 | 3351 | 43352 | Zeitsteuerung HK13 Mi 16-20 | <br/>
ZeitHK13Mi20-00 | 3352 | 43353 | Zeitsteuerung HK13 Mi 20-00 | <br/>
ZeitHK13Do00-04 | 3353 | 43354 | Zeitsteuerung HK13 Do 00-04 | <br/>
ZeitHK13Do04-08 | 3354 | 43355 | Zeitsteuerung HK13 Do 04-08 | <br/>
ZeitHK13Do08-12 | 3355 | 43356 | Zeitsteuerung HK13 Do 08-12 | <br/>
ZeitHK13Do12-16 | 3356 | 43357 | Zeitsteuerung HK13 Do 12-16 | <br/>
ZeitHK13Do16-20 | 3357 | 43358 | Zeitsteuerung HK13 Do 16-20 | <br/>
ZeitHK13Do20-00 | 3358 | 43359 | Zeitsteuerung HK13 Do 20-00 | <br/>
ZeitHK13Fr00-04 | 3359 | 43360 | Zeitsteuerung HK13 Fr 00-04 | <br/>
ZeitHK13Fr04-08 | 3360 | 43361 | Zeitsteuerung HK13 Fr 04-08 | <br/>
ZeitHK13Fr08-12 | 3361 | 43362 | Zeitsteuerung HK13 Fr 08-12 | <br/>
ZeitHK13Fr12-16 | 3362 | 43363 | Zeitsteuerung HK13 Fr 12-16 | <br/>
ZeitHK13Fr16-20 | 3363 | 43364 | Zeitsteuerung HK13 Fr 16-20 | <br/>
ZeitHK13Fr20-00 | 3364 | 43365 | Zeitsteuerung HK13 Fr 20-00 | <br/>
ZeitHK13Sa00-04 | 3365 | 43366 | Zeitsteuerung HK13 Sa 00-04 | <br/>
ZeitHK13Sa04-08 | 3366 | 43367 | Zeitsteuerung HK13 Sa 04-08 | <br/>
ZeitHK13Sa08-12 | 3367 | 43368 | Zeitsteuerung HK13 Sa 08-12 | <br/>
ZeitHK13Sa12-16 | 3368 | 43369 | Zeitsteuerung HK13 Sa 12-16 | <br/>
ZeitHK13Sa16-20 | 3369 | 43370 | Zeitsteuerung HK13 Sa 16-20 | <br/>
ZeitHK13Sa20-00 | 3370 | 43371 | Zeitsteuerung HK13 Sa 20-00 | <br/>
ZeitHK13So00-04 | 3371 | 43372 | Zeitsteuerung HK13 So 00-04 | <br/>
ZeitHK13So04-08 | 3372 | 43373 | Zeitsteuerung HK13 So 04-08 | <br/>
ZeitHK13So08-12 | 3373 | 43374 | Zeitsteuerung HK13 So 08-12 | <br/>
ZeitHK13So12-16 | 3374 | 43375 | Zeitsteuerung HK13 So 12-16 | <br/>
ZeitHK13So16-20 | 3375 | 43376 | Zeitsteuerung HK13 So 16-20 | <br/>
ZeitHK13So20-00 | 3376 | 43377 | Zeitsteuerung HK13 So 20-00 | <br/>
Feiertag01 | 3499 | 43500 | Feiertag 01 | <br/>
Feiertag02 | 3500 | 43501 | Feiertag 02 | <br/>
Feiertag03 | 3501 | 43502 | Feiertag 03 | <br/>
Feiertag04 | 3502 | 43503 | Feiertag 04 | <br/>
Feiertag05 | 3503 | 43504 | Feiertag 05 | <br/>
Feiertag06 | 3504 | 43505 | Feiertag 06 | <br/>
Feiertag07 | 3505 | 43506 | Feiertag 07 | <br/>
Feiertag08 | 3506 | 43507 | Feiertag 08 | <br/>
Feiertag09 | 3507 | 43508 | Feiertag 09 | <br/>
Feiertag10 | 3508 | 43509 | Feiertag 10 | <br/>
Feiertag11 | 3509 | 43510 | Feiertag 11 | <br/>
Feiertag12 | 3510 | 43511 | Feiertag 12 | <br/>
Feiertag13 | 3511 | 43512 | Feiertag 13 | <br/>
Feiertag14 | 3512 | 43513 | Feiertag 14 | <br/>
Feiertag15 | 3513 | 43514 | Feiertag 15 | <br/>
Feiertag16 | 3514 | 43515 | Feiertag 16 | <br/>
Feiertag17 | 3515 | 43516 | Feiertag 17 | <br/>
Feiertag18 | 3516 | 43517 | Feiertag 18 | <br/>
Feiertag19 | 3517 | 43518 | Feiertag 19 | <br/>
Feiertag20 | 3518 | 43519 | Feiertag 20 | <br/>
Ferien01-Start | 3519 | 43520 | Ferien 01 - Beginn | <br/>
Ferien01-Stop | 3520 | 43521 | Ferien 01 - Ende | <br/>
Ferien01-HKs | 3521 | 43522 | Ferien 01 - Regelkreise | <br/>
Ferien02-Start | 3522 | 43523 | Ferien 02 - Beginn | <br/>
Ferien02-Stop | 3523 | 43524 | Ferien 02 - Ende | <br/>
Ferien02-HKs | 3524 | 43525 | Ferien 02 - Regelkreise | <br/>
Ferien03-Start | 3525 | 43526 | Ferien 03 - Beginn | <br/>
Ferien03-Stop | 3526 | 43527 | Ferien 03 - Ende | <br/>
Ferien03-HKs | 3527 | 43528 | Ferien 03 - Regelkreise | <br/>
Ferien04-Start | 3528 | 43529 | Ferien 04 - Beginn | <br/>
Ferien04-Stop | 3529 | 43530 | Ferien 04 - Ende | <br/>
Ferien04-HKs | 3530 | 43531 | Ferien 04 - Regelkreise | <br/>
Ferien05-Start | 3531 | 43532 | Ferien 05 - Beginn | <br/>
Ferien05-Stop | 3532 | 43533 | Ferien 05 - Ende | <br/>
Ferien05-HKs | 3533 | 43534 | Ferien 05 - Regelkreise | <br/>
Ferien06-Start | 3534 | 43535 | Ferien 06 - Beginn | <br/>
Ferien06-Stop | 3535 | 43536 | Ferien 06 - Ende | <br/>
Ferien06-HKs | 3536 | 43537 | Ferien 06 - Regelkreise | <br/>
Ferien07-Start | 3537 | 43538 | Ferien 07 - Beginn | <br/>
Ferien07-Stop | 3538 | 43539 | Ferien 07 - Ende | <br/>
Ferien07-HKs | 3539 | 43540 | Ferien 07 - Regelkreise | <br/>
Ferien08-Start | 3540 | 43541 | Ferien 08 - Beginn | <br/>
Ferien08-Stop | 3541 | 43542 | Ferien 08 - Ende | <br/>
Ferien08-HKs | 3542 | 43543 | Ferien 08 - Regelkreise | <br/>
Ferien09-Start | 3543 | 43544 | Ferien 09 - Beginn | <br/>
Ferien09-Stop | 3544 | 43545 | Ferien 09 - Ende | <br/>
Ferien09-HKs | 3545 | 43546 | Ferien 09 - Regelkreise | <br/>
Ferien10-Start | 3546 | 43547 | Ferien 10 - Beginn | <br/>
Ferien10-Stop | 3547 | 43548 | Ferien 10 - Ende | <br/>
Ferien10-HKs | 3548 | 43549 | Ferien 10 - Regelkreise | <br/>
