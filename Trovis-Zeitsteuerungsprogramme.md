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


***

--------------------- temporäre Liste bis zur Einarbeitung in _registers.py

Kurzname	ID	HR	Beschreibung
ZeitHK1Mo00-04 | 3000 | 43001 | Zeitsteuerung HK1 Mo 00-04
ZeitHK1Mo04-08 | 3001 | 43002 | Zeitsteuerung HK1 Mo 04-08
ZeitHK1Mo08-12 | 3002 | 43003 | Zeitsteuerung HK1 Mo 08-12
ZeitHK1Mo12-16 | 3003 | 43004 | Zeitsteuerung HK1 Mo 12-16
ZeitHK1Mo16-20 | 3004 | 43005 | Zeitsteuerung HK1 Mo 16-20
ZeitHK1Mo20-00 | 3005 | 43006 | Zeitsteuerung HK1 Mo 20-00
ZeitHK1Di00-04 | 3006 | 43007 | Zeitsteuerung HK1 Di 00-04
ZeitHK1Di04-08 | 3007 | 43008 | Zeitsteuerung HK1 Di 04-08
ZeitHK1Di08-12 | 3008 | 43009 | Zeitsteuerung HK1 Di 08-12
ZeitHK1Di12-16 | 3009 | 43010 | Zeitsteuerung HK1 Di 12-16
ZeitHK1Di16-20 | 3010 | 43011 | Zeitsteuerung HK1 Di 16-20
ZeitHK1Di20-00 | 3011 | 43012 | Zeitsteuerung HK1 Di 20-00
ZeitHK1Mi00-04 | 3012 | 43013 | Zeitsteuerung HK1 Mi 00-04
ZeitHK1Mi04-08 | 3013 | 43014 | Zeitsteuerung HK1 Mi 04-08
ZeitHK1Mi08-12 | 3014 | 43015 | Zeitsteuerung HK1 Mi 08-12
ZeitHK1Mi12-16 | 3015 | 43016 | Zeitsteuerung HK1 Mi 12-16
ZeitHK1Mi16-20 | 3016 | 43017 | Zeitsteuerung HK1 Mi 16-20
ZeitHK1Mi20-00 | 3017 | 43018 | Zeitsteuerung HK1 Mi 20-00
ZeitHK1Do00-04 | 3018 | 43019 | Zeitsteuerung HK1 Do 00-04
ZeitHK1Do04-08 | 3019 | 43020 | Zeitsteuerung HK1 Do 04-08
ZeitHK1Do08-12 | 3020 | 43021 | Zeitsteuerung HK1 Do 08-12
ZeitHK1Do12-16 | 3021 | 43022 | Zeitsteuerung HK1 Do 12-16
ZeitHK1Do16-20 | 3022 | 43023 | Zeitsteuerung HK1 Do 16-20
ZeitHK1Do20-00 | 3023 | 43024 | Zeitsteuerung HK1 Do 20-00
ZeitHK1Fr00-04 | 3024 | 43025 | Zeitsteuerung HK1 Fr 00-04
ZeitHK1Fr04-08 | 3025 | 43026 | Zeitsteuerung HK1 Fr 04-08
ZeitHK1Fr08-12 | 3026 | 43027 | Zeitsteuerung HK1 Fr 08-12
ZeitHK1Fr12-16 | 3027 | 43028 | Zeitsteuerung HK1 Fr 12-16
ZeitHK1Fr16-20 | 3028 | 43029 | Zeitsteuerung HK1 Fr 16-20
ZeitHK1Fr20-00 | 3029 | 43030 | Zeitsteuerung HK1 Fr 20-00
ZeitHK1Sa00-04 | 3030 | 43031 | Zeitsteuerung HK1 Sa 00-04
ZeitHK1Sa04-08 | 3031 | 43032 | Zeitsteuerung HK1 Sa 04-08
ZeitHK1Sa08-12 | 3032 | 43033 | Zeitsteuerung HK1 Sa 08-12
ZeitHK1Sa12-16 | 3033 | 43034 | Zeitsteuerung HK1 Sa 12-16
ZeitHK1Sa16-20 | 3034 | 43035 | Zeitsteuerung HK1 Sa 16-20
ZeitHK1Sa20-00 | 3035 | 43036 | Zeitsteuerung HK1 Sa 20-00
ZeitHK1So00-04 | 3036 | 43037 | Zeitsteuerung HK1 So 00-04
ZeitHK1So04-08 | 3037 | 43038 | Zeitsteuerung HK1 So 04-08
ZeitHK1So08-12 | 3038 | 43039 | Zeitsteuerung HK1 So 08-12
ZeitHK1So12-16 | 3039 | 43040 | Zeitsteuerung HK1 So 12-16
ZeitHK1So16-20 | 3040 | 43041 | Zeitsteuerung HK1 So 16-20
ZeitHK1So20-00 | 3041 | 43042 | Zeitsteuerung HK1 So 20-00
ZeitHK2Mo00-04 | 3042 | 43043 | Zeitsteuerung HK2 Mo 00-04
ZeitHK2Mo04-08 | 3043 | 43044 | Zeitsteuerung HK2 Mo 04-08
ZeitHK2Mo08-12 | 3044 | 43045 | Zeitsteuerung HK2 Mo 08-12
ZeitHK2Mo12-16 | 3045 | 43046 | Zeitsteuerung HK2 Mo 12-16
ZeitHK2Mo16-20 | 3046 | 43047 | Zeitsteuerung HK2 Mo 16-20
ZeitHK2Mo20-00 | 3047 | 43048 | Zeitsteuerung HK2 Mo 20-00
ZeitHK2Di00-04 | 3048 | 43049 | Zeitsteuerung HK2 Di 00-04
ZeitHK2Di04-08 | 3049 | 43050 | Zeitsteuerung HK2 Di 04-08
ZeitHK2Di08-12 | 3050 | 43051 | Zeitsteuerung HK2 Di 08-12
ZeitHK2Di12-16 | 3051 | 43052 | Zeitsteuerung HK2 Di 12-16
ZeitHK2Di16-20 | 3052 | 43053 | Zeitsteuerung HK2 Di 16-20
ZeitHK2Di20-00 | 3053 | 43054 | Zeitsteuerung HK2 Di 20-00
ZeitHK2Mi00-04 | 3054 | 43055 | Zeitsteuerung HK2 Mi 00-04
ZeitHK2Mi04-08 | 3055 | 43056 | Zeitsteuerung HK2 Mi 04-08
ZeitHK2Mi08-12 | 3056 | 43057 | Zeitsteuerung HK2 Mi 08-12
ZeitHK2Mi12-16 | 3057 | 43058 | Zeitsteuerung HK2 Mi 12-16
ZeitHK2Mi16-20 | 3058 | 43059 | Zeitsteuerung HK2 Mi 16-20
ZeitHK2Mi20-00 | 3059 | 43060 | Zeitsteuerung HK2 Mi 20-00
ZeitHK2Do00-04 | 3060 | 43061 | Zeitsteuerung HK2 Do 00-04
ZeitHK2Do04-08 | 3061 | 43062 | Zeitsteuerung HK2 Do 04-08
ZeitHK2Do08-12 | 3062 | 43063 | Zeitsteuerung HK2 Do 08-12
ZeitHK2Do12-16 | 3063 | 43064 | Zeitsteuerung HK2 Do 12-16
ZeitHK2Do16-20 | 3064 | 43065 | Zeitsteuerung HK2 Do 16-20
ZeitHK2Do20-00 | 3065 | 43066 | Zeitsteuerung HK2 Do 20-00
ZeitHK2Fr00-04 | 3066 | 43067 | Zeitsteuerung HK2 Fr 00-04
ZeitHK2Fr04-08 | 3067 | 43068 | Zeitsteuerung HK2 Fr 04-08
ZeitHK2Fr08-12 | 3068 | 43069 | Zeitsteuerung HK2 Fr 08-12
ZeitHK2Fr12-16 | 3069 | 43070 | Zeitsteuerung HK2 Fr 12-16
ZeitHK2Fr16-20 | 3070 | 43071 | Zeitsteuerung HK2 Fr 16-20
ZeitHK2Fr20-00 | 3071 | 43072 | Zeitsteuerung HK2 Fr 20-00
ZeitHK2Sa00-04 | 3072 | 43073 | Zeitsteuerung HK2 Sa 00-04
ZeitHK2Sa04-08 | 3073 | 43074 | Zeitsteuerung HK2 Sa 04-08
ZeitHK2Sa08-12 | 3074 | 43075 | Zeitsteuerung HK2 Sa 08-12
ZeitHK2Sa12-16 | 3075 | 43076 | Zeitsteuerung HK2 Sa 12-16
ZeitHK2Sa16-20 | 3076 | 43077 | Zeitsteuerung HK2 Sa 16-20
ZeitHK2Sa20-00 | 3077 | 43078 | Zeitsteuerung HK2 Sa 20-00
ZeitHK2So00-04 | 3078 | 43079 | Zeitsteuerung HK2 So 00-04
ZeitHK2So04-08 | 3079 | 43080 | Zeitsteuerung HK2 So 04-08
ZeitHK2So08-12 | 3080 | 43081 | Zeitsteuerung HK2 So 08-12
ZeitHK2So12-16 | 3081 | 43082 | Zeitsteuerung HK2 So 12-16
ZeitHK2So16-20 | 3082 | 43083 | Zeitsteuerung HK2 So 16-20
ZeitHK2So20-00 | 3083 | 43084 | Zeitsteuerung HK2 So 20-00
ZeitHK3Mo00-04 | 3084 | 43085 | Zeitsteuerung HK3 Mo 00-04
ZeitHK3Mo04-08 | 3085 | 43086 | Zeitsteuerung HK3 Mo 04-08
ZeitHK3Mo08-12 | 3086 | 43087 | Zeitsteuerung HK3 Mo 08-12
ZeitHK3Mo12-16 | 3087 | 43088 | Zeitsteuerung HK3 Mo 12-16
ZeitHK3Mo16-20 | 3088 | 43089 | Zeitsteuerung HK3 Mo 16-20
ZeitHK3Mo20-00 | 3089 | 43090 | Zeitsteuerung HK3 Mo 20-00
ZeitHK3Di00-04 | 3090 | 43091 | Zeitsteuerung HK3 Di 00-04
ZeitHK3Di04-08 | 3091 | 43092 | Zeitsteuerung HK3 Di 04-08
ZeitHK3Di08-12 | 3092 | 43093 | Zeitsteuerung HK3 Di 08-12
ZeitHK3Di12-16 | 3093 | 43094 | Zeitsteuerung HK3 Di 12-16
ZeitHK3Di16-20 | 3094 | 43095 | Zeitsteuerung HK3 Di 16-20
ZeitHK3Di20-00 | 3095 | 43096 | Zeitsteuerung HK3 Di 20-00
ZeitHK3Mi00-04 | 3096 | 43097 | Zeitsteuerung HK3 Mi 00-04
ZeitHK3Mi04-08 | 3097 | 43098 | Zeitsteuerung HK3 Mi 04-08
ZeitHK3Mi08-12 | 3098 | 43099 | Zeitsteuerung HK3 Mi 08-12
ZeitHK3Mi12-16 | 3099 | 43100 | Zeitsteuerung HK3 Mi 12-16
ZeitHK3Mi16-20 | 3100 | 43101 | Zeitsteuerung HK3 Mi 16-20
ZeitHK3Mi20-00 | 3101 | 43102 | Zeitsteuerung HK3 Mi 20-00
ZeitHK3Do00-04 | 3102 | 43103 | Zeitsteuerung HK3 Do 00-04
ZeitHK3Do04-08 | 3103 | 43104 | Zeitsteuerung HK3 Do 04-08
ZeitHK3Do08-12 | 3104 | 43105 | Zeitsteuerung HK3 Do 08-12
ZeitHK3Do12-16 | 3105 | 43106 | Zeitsteuerung HK3 Do 12-16
ZeitHK3Do16-20 | 3106 | 43107 | Zeitsteuerung HK3 Do 16-20
ZeitHK3Do20-00 | 3107 | 43108 | Zeitsteuerung HK3 Do 20-00
ZeitHK3Fr00-04 | 3108 | 43109 | Zeitsteuerung HK3 Fr 00-04
ZeitHK3Fr04-08 | 3109 | 43110 | Zeitsteuerung HK3 Fr 04-08
ZeitHK3Fr08-12 | 3110 | 43111 | Zeitsteuerung HK3 Fr 08-12
ZeitHK3Fr12-16 | 3111 | 43112 | Zeitsteuerung HK3 Fr 12-16
ZeitHK3Fr16-20 | 3112 | 43113 | Zeitsteuerung HK3 Fr 16-20
ZeitHK3Fr20-00 | 3113 | 43114 | Zeitsteuerung HK3 Fr 20-00
ZeitHK3Sa00-04 | 3114 | 43115 | Zeitsteuerung HK3 Sa 00-04
ZeitHK3Sa04-08 | 3115 | 43116 | Zeitsteuerung HK3 Sa 04-08
ZeitHK3Sa08-12 | 3116 | 43117 | Zeitsteuerung HK3 Sa 08-12
ZeitHK3Sa12-16 | 3117 | 43118 | Zeitsteuerung HK3 Sa 12-16
ZeitHK3Sa16-20 | 3118 | 43119 | Zeitsteuerung HK3 Sa 16-20
ZeitHK3Sa20-00 | 3119 | 43120 | Zeitsteuerung HK3 Sa 20-00
ZeitHK3So00-04 | 3120 | 43121 | Zeitsteuerung HK3 So 00-04
ZeitHK3So04-08 | 3121 | 43122 | Zeitsteuerung HK3 So 04-08
ZeitHK3So08-12 | 3122 | 43123 | Zeitsteuerung HK3 So 08-12
ZeitHK3So12-16 | 3123 | 43124 | Zeitsteuerung HK3 So 12-16
ZeitHK3So16-20 | 3124 | 43125 | Zeitsteuerung HK3 So 16-20
ZeitHK3So20-00 | 3125 | 43126 | Zeitsteuerung HK3 So 20-00
ZeitWWMo00-04 | 3126 | 43127 | Zeitsteuerung WW Mo 00-04
ZeitWWMo04-08 | 3127 | 43128 | Zeitsteuerung WW Mo 04-08
ZeitWWMo08-12 | 3128 | 43129 | Zeitsteuerung WW Mo 08-12
ZeitWWMo12-16 | 3129 | 43130 | Zeitsteuerung WW Mo 12-16
ZeitWWMo16-20 | 3130 | 43131 | Zeitsteuerung WW Mo 16-20
ZeitWWMo20-00 | 3131 | 43132 | Zeitsteuerung WW Mo 20-00
ZeitWWDi00-04 | 3132 | 43133 | Zeitsteuerung WW Di 00-04
ZeitWWDi04-08 | 3133 | 43134 | Zeitsteuerung WW Di 04-08
ZeitWWDi08-12 | 3134 | 43135 | Zeitsteuerung WW Di 08-12
ZeitWWDi12-16 | 3135 | 43136 | Zeitsteuerung WW Di 12-16
ZeitWWDi16-20 | 3136 | 43137 | Zeitsteuerung WW Di 16-20
ZeitWWDi20-00 | 3137 | 43138 | Zeitsteuerung WW Di 20-00
ZeitWWMi00-04 | 3138 | 43139 | Zeitsteuerung WW Mi 00-04
ZeitWWMi04-08 | 3139 | 43140 | Zeitsteuerung WW Mi 04-08
ZeitWWMi08-12 | 3140 | 43141 | Zeitsteuerung WW Mi 08-12
ZeitWWMi12-16 | 3141 | 43142 | Zeitsteuerung WW Mi 12-16
ZeitWWMi16-20 | 3142 | 43143 | Zeitsteuerung WW Mi 16-20
ZeitWWMi20-00 | 3143 | 43144 | Zeitsteuerung WW Mi 20-00
ZeitWWDo00-04 | 3144 | 43145 | Zeitsteuerung WW Do 00-04
ZeitWWDo04-08 | 3145 | 43146 | Zeitsteuerung WW Do 04-08
ZeitWWDo08-12 | 3146 | 43147 | Zeitsteuerung WW Do 08-12
ZeitWWDo12-16 | 3147 | 43148 | Zeitsteuerung WW Do 12-16
ZeitWWDo16-20 | 3148 | 43149 | Zeitsteuerung WW Do 16-20
ZeitWWDo20-00 | 3149 | 43150 | Zeitsteuerung WW Do 20-00
ZeitWWFr00-04 | 3150 | 43151 | Zeitsteuerung WW Fr 00-04
ZeitWWFr04-08 | 3151 | 43152 | Zeitsteuerung WW Fr 04-08
ZeitWWFr08-12 | 3152 | 43153 | Zeitsteuerung WW Fr 08-12
ZeitWWFr12-16 | 3153 | 43154 | Zeitsteuerung WW Fr 12-16
ZeitWWFr16-20 | 3154 | 43155 | Zeitsteuerung WW Fr 16-20
ZeitWWFr20-00 | 3155 | 43156 | Zeitsteuerung WW Fr 20-00
ZeitWWSa00-04 | 3156 | 43157 | Zeitsteuerung WW Sa 00-04
ZeitWWSa04-08 | 3157 | 43158 | Zeitsteuerung WW Sa 04-08
ZeitWWSa08-12 | 3158 | 43159 | Zeitsteuerung WW Sa 08-12
ZeitWWSa12-16 | 3159 | 43160 | Zeitsteuerung WW Sa 12-16
ZeitWWSa16-20 | 3160 | 43161 | Zeitsteuerung WW Sa 16-20
ZeitWWSa20-00 | 3161 | 43162 | Zeitsteuerung WW Sa 20-00
ZeitWWSo00-04 | 3162 | 43163 | Zeitsteuerung WW So 00-04
ZeitWWSo04-08 | 3163 | 43164 | Zeitsteuerung WW So 04-08
ZeitWWSo08-12 | 3164 | 43165 | Zeitsteuerung WW So 08-12
ZeitWWSo12-16 | 3165 | 43166 | Zeitsteuerung WW So 12-16
ZeitWWSo16-20 | 3166 | 43167 | Zeitsteuerung WW So 16-20
ZeitWWSo20-00 | 3167 | 43168 | Zeitsteuerung WW So 20-00
ZeitZPMo00-04 | 3168 | 43169 | Zeitsteuerung ZP Mo 00-04
ZeitZPMo04-08 | 3169 | 43170 | Zeitsteuerung ZP Mo 04-08
ZeitZPMo08-12 | 3170 | 43171 | Zeitsteuerung ZP Mo 08-12
ZeitZPMo12-16 | 3171 | 43172 | Zeitsteuerung ZP Mo 12-16
ZeitZPMo16-20 | 3172 | 43173 | Zeitsteuerung ZP Mo 16-20
ZeitZPMo20-00 | 3173 | 43174 | Zeitsteuerung ZP Mo 20-00
ZeitZPDi00-04 | 3174 | 43175 | Zeitsteuerung ZP Di 00-04
ZeitZPDi04-08 | 3175 | 43176 | Zeitsteuerung ZP Di 04-08
ZeitZPDi08-12 | 3176 | 43177 | Zeitsteuerung ZP Di 08-12
ZeitZPDi12-16 | 3177 | 43178 | Zeitsteuerung ZP Di 12-16
ZeitZPDi16-20 | 3178 | 43179 | Zeitsteuerung ZP Di 16-20
ZeitZPDi20-00 | 3179 | 43180 | Zeitsteuerung ZP Di 20-00
ZeitZPMi00-04 | 3180 | 43181 | Zeitsteuerung ZP Mi 00-04
ZeitZPMi04-08 | 3181 | 43182 | Zeitsteuerung ZP Mi 04-08
ZeitZPMi08-12 | 3182 | 43183 | Zeitsteuerung ZP Mi 08-12
ZeitZPMi12-16 | 3183 | 43184 | Zeitsteuerung ZP Mi 12-16
ZeitZPMi16-20 | 3184 | 43185 | Zeitsteuerung ZP Mi 16-20
ZeitZPMi20-00 | 3185 | 43186 | Zeitsteuerung ZP Mi 20-00
ZeitZPDo00-04 | 3186 | 43187 | Zeitsteuerung ZP Do 00-04
ZeitZPDo04-08 | 3187 | 43188 | Zeitsteuerung ZP Do 04-08
ZeitZPDo08-12 | 3188 | 43189 | Zeitsteuerung ZP Do 08-12
ZeitZPDo12-16 | 3189 | 43190 | Zeitsteuerung ZP Do 12-16
ZeitZPDo16-20 | 3190 | 43191 | Zeitsteuerung ZP Do 16-20
ZeitZPDo20-00 | 3191 | 43192 | Zeitsteuerung ZP Do 20-00
ZeitZPFr00-04 | 3192 | 43193 | Zeitsteuerung ZP Fr 00-04
ZeitZPFr04-08 | 3193 | 43194 | Zeitsteuerung ZP Fr 04-08
ZeitZPFr08-12 | 3194 | 43195 | Zeitsteuerung ZP Fr 08-12
ZeitZPFr12-16 | 3195 | 43196 | Zeitsteuerung ZP Fr 12-16
ZeitZPFr16-20 | 3196 | 43197 | Zeitsteuerung ZP Fr 16-20
ZeitZPFr20-00 | 3197 | 43198 | Zeitsteuerung ZP Fr 20-00
ZeitZPSa00-04 | 3198 | 43199 | Zeitsteuerung ZP Sa 00-04
ZeitZPSa04-08 | 3199 | 43200 | Zeitsteuerung ZP Sa 04-08
ZeitZPSa08-12 | 3200 | 43201 | Zeitsteuerung ZP Sa 08-12
ZeitZPSa12-16 | 3201 | 43202 | Zeitsteuerung ZP Sa 12-16
ZeitZPSa16-20 | 3202 | 43203 | Zeitsteuerung ZP Sa 16-20
ZeitZPSa20-00 | 3203 | 43204 | Zeitsteuerung ZP Sa 20-00
ZeitZPSo00-04 | 3204 | 43205 | Zeitsteuerung ZP So 00-04
ZeitZPSo04-08 | 3205 | 43206 | Zeitsteuerung ZP So 04-08
ZeitZPSo08-12 | 3206 | 43207 | Zeitsteuerung ZP So 08-12
ZeitZPSo12-16 | 3207 | 43208 | Zeitsteuerung ZP So 12-16
ZeitZPSo16-20 | 3208 | 43209 | Zeitsteuerung ZP So 16-20
ZeitZPSo20-00 | 3209 | 43210 | Zeitsteuerung ZP So 20-00
ZeitMBusMo00-04 | 3210 | 43211 | Zeitsteuerung MBus Mo 00-04
ZeitMBusMo04-08 | 3211 | 43212 | Zeitsteuerung MBus Mo 04-08
ZeitMBusMo08-12 | 3212 | 43213 | Zeitsteuerung MBus Mo 08-12
ZeitMBusMo12-16 | 3213 | 43214 | Zeitsteuerung MBus Mo 12-16
ZeitMBusMo16-20 | 3214 | 43215 | Zeitsteuerung MBus Mo 16-20
ZeitMBusMo20-00 | 3215 | 43216 | Zeitsteuerung MBus Mo 20-00
ZeitMBusDi00-04 | 3216 | 43217 | Zeitsteuerung MBus Di 00-04
ZeitMBusDi04-08 | 3217 | 43218 | Zeitsteuerung MBus Di 04-08
ZeitMBusDi08-12 | 3218 | 43219 | Zeitsteuerung MBus Di 08-12
ZeitMBusDi12-16 | 3219 | 43220 | Zeitsteuerung MBus Di 12-16
ZeitMBusDi16-20 | 3220 | 43221 | Zeitsteuerung MBus Di 16-20
ZeitMBusDi20-00 | 3221 | 43222 | Zeitsteuerung MBus Di 20-00
ZeitMBusMi00-04 | 3222 | 43223 | Zeitsteuerung MBus Mi 00-04
ZeitMBusMi04-08 | 3223 | 43224 | Zeitsteuerung MBus Mi 04-08
ZeitMBusMi08-12 | 3224 | 43225 | Zeitsteuerung MBus Mi 08-12
ZeitMBusMi12-16 | 3225 | 43226 | Zeitsteuerung MBus Mi 12-16
ZeitMBusMi16-20 | 3226 | 43227 | Zeitsteuerung MBus Mi 16-20
ZeitMBusMi20-00 | 3227 | 43228 | Zeitsteuerung MBus Mi 20-00
ZeitMBusDo00-04 | 3228 | 43229 | Zeitsteuerung MBus Do 00-04
ZeitMBusDo04-08 | 3229 | 43230 | Zeitsteuerung MBus Do 04-08
ZeitMBusDo08-12 | 3230 | 43231 | Zeitsteuerung MBus Do 08-12
ZeitMBusDo12-16 | 3231 | 43232 | Zeitsteuerung MBus Do 12-16
ZeitMBusDo16-20 | 3232 | 43233 | Zeitsteuerung MBus Do 16-20
ZeitMBusDo20-00 | 3233 | 43234 | Zeitsteuerung MBus Do 20-00
ZeitMBusFr00-04 | 3234 | 43235 | Zeitsteuerung MBus Fr 00-04
ZeitMBusFr04-08 | 3235 | 43236 | Zeitsteuerung MBus Fr 04-08
ZeitMBusFr08-12 | 3236 | 43237 | Zeitsteuerung MBus Fr 08-12
ZeitMBusFr12-16 | 3237 | 43238 | Zeitsteuerung MBus Fr 12-16
ZeitMBusFr16-20 | 3238 | 43239 | Zeitsteuerung MBus Fr 16-20
ZeitMBusFr20-00 | 3239 | 43240 | Zeitsteuerung MBus Fr 20-00
ZeitMBusSa00-04 | 3240 | 43241 | Zeitsteuerung MBus Sa 00-04
ZeitMBusSa04-08 | 3241 | 43242 | Zeitsteuerung MBus Sa 04-08
ZeitMBusSa08-12 | 3242 | 43243 | Zeitsteuerung MBus Sa 08-12
ZeitMBusSa12-16 | 3243 | 43244 | Zeitsteuerung MBus Sa 12-16
ZeitMBusSa16-20 | 3244 | 43245 | Zeitsteuerung MBus Sa 16-20
ZeitMBusSa20-00 | 3245 | 43246 | Zeitsteuerung MBus Sa 20-00
ZeitMBusSo00-04 | 3246 | 43247 | Zeitsteuerung MBus So 00-04
ZeitMBusSo04-08 | 3247 | 43248 | Zeitsteuerung MBus So 04-08
ZeitMBusSo08-12 | 3248 | 43249 | Zeitsteuerung MBus So 08-12
ZeitMBusSo12-16 | 3249 | 43250 | Zeitsteuerung MBus So 12-16
ZeitMBusSo16-20 | 3250 | 43251 | Zeitsteuerung MBus So 16-20
ZeitMBusSo20-00 | 3251 | 43252 | Zeitsteuerung MBus So 20-00
ZeitHK11Mo00-04 | 3252 | 43253 | Zeitsteuerung HK11 Mo 00-04
ZeitHK11Mo04-08 | 3253 | 43254 | Zeitsteuerung HK11 Mo 04-08
ZeitHK11Mo08-12 | 3254 | 43255 | Zeitsteuerung HK11 Mo 08-12
ZeitHK11Mo12-16 | 3255 | 43256 | Zeitsteuerung HK11 Mo 12-16
ZeitHK11Mo16-20 | 3256 | 43257 | Zeitsteuerung HK11 Mo 16-20
ZeitHK11Mo20-00 | 3257 | 43258 | Zeitsteuerung HK11 Mo 20-00
ZeitHK11Di00-04 | 3258 | 43259 | Zeitsteuerung HK11 Di 00-04
ZeitHK11Di04-08 | 3259 | 43260 | Zeitsteuerung HK11 Di 04-08
ZeitHK11Di08-12 | 3260 | 43261 | Zeitsteuerung HK11 Di 08-12
ZeitHK11Di12-16 | 3261 | 43262 | Zeitsteuerung HK11 Di 12-16
ZeitHK11Di16-20 | 3262 | 43263 | Zeitsteuerung HK11 Di 16-20
ZeitHK11Di20-00 | 3263 | 43264 | Zeitsteuerung HK11 Di 20-00
ZeitHK11Mi00-04 | 3264 | 43265 | Zeitsteuerung HK11 Mi 00-04
ZeitHK11Mi04-08 | 3265 | 43266 | Zeitsteuerung HK11 Mi 04-08
ZeitHK11Mi08-12 | 3266 | 43267 | Zeitsteuerung HK11 Mi 08-12
ZeitHK11Mi12-16 | 3267 | 43268 | Zeitsteuerung HK11 Mi 12-16
ZeitHK11Mi16-20 | 3268 | 43269 | Zeitsteuerung HK11 Mi 16-20
ZeitHK11Mi20-00 | 3269 | 43270 | Zeitsteuerung HK11 Mi 20-00
ZeitHK11Do00-04 | 3270 | 43271 | Zeitsteuerung HK11 Do 00-04
ZeitHK11Do04-08 | 3271 | 43272 | Zeitsteuerung HK11 Do 04-08
ZeitHK11Do08-12 | 3272 | 43273 | Zeitsteuerung HK11 Do 08-12
ZeitHK11Do12-16 | 3273 | 43274 | Zeitsteuerung HK11 Do 12-16
ZeitHK11Do16-20 | 3274 | 43275 | Zeitsteuerung HK11 Do 16-20
ZeitHK11Do20-00 | 3275 | 43276 | Zeitsteuerung HK11 Do 20-00
ZeitHK11Fr00-04 | 3276 | 43277 | Zeitsteuerung HK11 Fr 00-04
ZeitHK11Fr04-08 | 3277 | 43278 | Zeitsteuerung HK11 Fr 04-08
ZeitHK11Fr08-12 | 3278 | 43279 | Zeitsteuerung HK11 Fr 08-12
ZeitHK11Fr12-16 | 3279 | 43280 | Zeitsteuerung HK11 Fr 12-16
ZeitHK11Fr16-20 | 3280 | 43281 | Zeitsteuerung HK11 Fr 16-20
ZeitHK11Fr20-00 | 3281 | 43282 | Zeitsteuerung HK11 Fr 20-00
ZeitHK11Sa00-04 | 3282 | 43283 | Zeitsteuerung HK11 Sa 00-04
ZeitHK11Sa04-08 | 3283 | 43284 | Zeitsteuerung HK11 Sa 04-08
ZeitHK11Sa08-12 | 3284 | 43285 | Zeitsteuerung HK11 Sa 08-12
ZeitHK11Sa12-16 | 3285 | 43286 | Zeitsteuerung HK11 Sa 12-16
ZeitHK11Sa16-20 | 3286 | 43287 | Zeitsteuerung HK11 Sa 16-20
ZeitHK11Sa20-00 | 3287 | 43288 | Zeitsteuerung HK11 Sa 20-00
ZeitHK11So00-04 | 3288 | 43289 | Zeitsteuerung HK11 So 00-04
ZeitHK11So04-08 | 3289 | 43290 | Zeitsteuerung HK11 So 04-08
ZeitHK11So08-12 | 3290 | 43291 | Zeitsteuerung HK11 So 08-12
ZeitHK11So12-16 | 3291 | 43292 | Zeitsteuerung HK11 So 12-16
ZeitHK11So16-20 | 3292 | 43293 | Zeitsteuerung HK11 So 16-20
ZeitHK11So20-00 | 3293 | 43294 | Zeitsteuerung HK11 So 20-00
ZeitHK12Mo00-04 | 3294 | 43295 | Zeitsteuerung HK12 Mo 00-04
ZeitHK12Mo04-08 | 3295 | 43296 | Zeitsteuerung HK12 Mo 04-08
ZeitHK12Mo08-12 | 3296 | 43297 | Zeitsteuerung HK12 Mo 08-12
ZeitHK12Mo12-16 | 3297 | 43298 | Zeitsteuerung HK12 Mo 12-16
ZeitHK12Mo16-20 | 3298 | 43299 | Zeitsteuerung HK12 Mo 16-20
ZeitHK12Mo20-00 | 3299 | 43300 | Zeitsteuerung HK12 Mo 20-00
ZeitHK12Di00-04 | 3300 | 43301 | Zeitsteuerung HK12 Di 00-04
ZeitHK12Di04-08 | 3301 | 43302 | Zeitsteuerung HK12 Di 04-08
ZeitHK12Di08-12 | 3302 | 43303 | Zeitsteuerung HK12 Di 08-12
ZeitHK12Di12-16 | 3303 | 43304 | Zeitsteuerung HK12 Di 12-16
ZeitHK12Di16-20 | 3304 | 43305 | Zeitsteuerung HK12 Di 16-20
ZeitHK12Di20-00 | 3305 | 43306 | Zeitsteuerung HK12 Di 20-00
ZeitHK12Mi00-04 | 3306 | 43307 | Zeitsteuerung HK12 Mi 00-04
ZeitHK12Mi04-08 | 3307 | 43308 | Zeitsteuerung HK12 Mi 04-08
ZeitHK12Mi08-12 | 3308 | 43309 | Zeitsteuerung HK12 Mi 08-12
ZeitHK12Mi12-16 | 3309 | 43310 | Zeitsteuerung HK12 Mi 12-16
ZeitHK12Mi16-20 | 3310 | 43311 | Zeitsteuerung HK12 Mi 16-20
ZeitHK12Mi20-00 | 3311 | 43312 | Zeitsteuerung HK12 Mi 20-00
ZeitHK12Do00-04 | 3312 | 43313 | Zeitsteuerung HK12 Do 00-04
ZeitHK12Do04-08 | 3313 | 43314 | Zeitsteuerung HK12 Do 04-08
ZeitHK12Do08-12 | 3314 | 43315 | Zeitsteuerung HK12 Do 08-12
ZeitHK12Do12-16 | 3315 | 43316 | Zeitsteuerung HK12 Do 12-16
ZeitHK12Do16-20 | 3316 | 43317 | Zeitsteuerung HK12 Do 16-20
ZeitHK12Do20-00 | 3317 | 43318 | Zeitsteuerung HK12 Do 20-00
ZeitHK12Fr00-04 | 3318 | 43319 | Zeitsteuerung HK12 Fr 00-04
ZeitHK12Fr04-08 | 3319 | 43320 | Zeitsteuerung HK12 Fr 04-08
ZeitHK12Fr08-12 | 3320 | 43321 | Zeitsteuerung HK12 Fr 08-12
ZeitHK12Fr12-16 | 3321 | 43322 | Zeitsteuerung HK12 Fr 12-16
ZeitHK12Fr16-20 | 3322 | 43323 | Zeitsteuerung HK12 Fr 16-20
ZeitHK12Fr20-00 | 3323 | 43324 | Zeitsteuerung HK12 Fr 20-00
ZeitHK12Sa00-04 | 3324 | 43325 | Zeitsteuerung HK12 Sa 00-04
ZeitHK12Sa04-08 | 3325 | 43326 | Zeitsteuerung HK12 Sa 04-08
ZeitHK12Sa08-12 | 3326 | 43327 | Zeitsteuerung HK12 Sa 08-12
ZeitHK12Sa12-16 | 3327 | 43328 | Zeitsteuerung HK12 Sa 12-16
ZeitHK12Sa16-20 | 3328 | 43329 | Zeitsteuerung HK12 Sa 16-20
ZeitHK12Sa20-00 | 3329 | 43330 | Zeitsteuerung HK12 Sa 20-00
ZeitHK12So00-04 | 3330 | 43331 | Zeitsteuerung HK12 So 00-04
ZeitHK12So04-08 | 3331 | 43332 | Zeitsteuerung HK12 So 04-08
ZeitHK12So08-12 | 3332 | 43333 | Zeitsteuerung HK12 So 08-12
ZeitHK12So12-16 | 3333 | 43334 | Zeitsteuerung HK12 So 12-16
ZeitHK12So16-20 | 3334 | 43335 | Zeitsteuerung HK12 So 16-20
ZeitHK12So20-00 | 3335 | 43336 | Zeitsteuerung HK12 So 20-00
ZeitHK13Mo00-04 | 3336 | 43337 | Zeitsteuerung HK13 Mo 00-04
ZeitHK13Mo04-08 | 3337 | 43338 | Zeitsteuerung HK13 Mo 04-08
ZeitHK13Mo08-12 | 3338 | 43339 | Zeitsteuerung HK13 Mo 08-12
ZeitHK13Mo12-16 | 3339 | 43340 | Zeitsteuerung HK13 Mo 12-16
ZeitHK13Mo16-20 | 3340 | 43341 | Zeitsteuerung HK13 Mo 16-20
ZeitHK13Mo20-00 | 3341 | 43342 | Zeitsteuerung HK13 Mo 20-00
ZeitHK13Di00-04 | 3342 | 43343 | Zeitsteuerung HK13 Di 00-04
ZeitHK13Di04-08 | 3343 | 43344 | Zeitsteuerung HK13 Di 04-08
ZeitHK13Di08-12 | 3344 | 43345 | Zeitsteuerung HK13 Di 08-12
ZeitHK13Di12-16 | 3345 | 43346 | Zeitsteuerung HK13 Di 12-16
ZeitHK13Di16-20 | 3346 | 43347 | Zeitsteuerung HK13 Di 16-20
ZeitHK13Di20-00 | 3347 | 43348 | Zeitsteuerung HK13 Di 20-00
ZeitHK13Mi00-04 | 3348 | 43349 | Zeitsteuerung HK13 Mi 00-04
ZeitHK13Mi04-08 | 3349 | 43350 | Zeitsteuerung HK13 Mi 04-08
ZeitHK13Mi08-12 | 3350 | 43351 | Zeitsteuerung HK13 Mi 08-12
ZeitHK13Mi12-16 | 3351 | 43352 | Zeitsteuerung HK13 Mi 12-16
ZeitHK13Mi16-20 | 3352 | 43353 | Zeitsteuerung HK13 Mi 16-20
ZeitHK13Mi20-00 | 3353 | 43354 | Zeitsteuerung HK13 Mi 20-00
ZeitHK13Do00-04 | 3354 | 43355 | Zeitsteuerung HK13 Do 00-04
ZeitHK13Do04-08 | 3355 | 43356 | Zeitsteuerung HK13 Do 04-08
ZeitHK13Do08-12 | 3356 | 43357 | Zeitsteuerung HK13 Do 08-12
ZeitHK13Do12-16 | 3357 | 43358 | Zeitsteuerung HK13 Do 12-16
ZeitHK13Do16-20 | 3358 | 43359 | Zeitsteuerung HK13 Do 16-20
ZeitHK13Do20-00 | 3359 | 43360 | Zeitsteuerung HK13 Do 20-00
ZeitHK13Fr00-04 | 3360 | 43361 | Zeitsteuerung HK13 Fr 00-04
ZeitHK13Fr04-08 | 3361 | 43362 | Zeitsteuerung HK13 Fr 04-08
ZeitHK13Fr08-12 | 3362 | 43363 | Zeitsteuerung HK13 Fr 08-12
ZeitHK13Fr12-16 | 3363 | 43364 | Zeitsteuerung HK13 Fr 12-16
ZeitHK13Fr16-20 | 3364 | 43365 | Zeitsteuerung HK13 Fr 16-20
ZeitHK13Fr20-00 | 3365 | 43366 | Zeitsteuerung HK13 Fr 20-00
ZeitHK13Sa00-04 | 3366 | 43367 | Zeitsteuerung HK13 Sa 00-04
ZeitHK13Sa04-08 | 3367 | 43368 | Zeitsteuerung HK13 Sa 04-08
ZeitHK13Sa08-12 | 3368 | 43369 | Zeitsteuerung HK13 Sa 08-12
ZeitHK13Sa12-16 | 3369 | 43370 | Zeitsteuerung HK13 Sa 12-16
ZeitHK13Sa16-20 | 3370 | 43371 | Zeitsteuerung HK13 Sa 16-20
ZeitHK13Sa20-00 | 3371 | 43372 | Zeitsteuerung HK13 Sa 20-00
ZeitHK13So00-04 | 3372 | 43373 | Zeitsteuerung HK13 So 00-04
ZeitHK13So04-08 | 3373 | 43374 | Zeitsteuerung HK13 So 04-08
ZeitHK13So08-12 | 3374 | 43375 | Zeitsteuerung HK13 So 08-12
ZeitHK13So12-16 | 3375 | 43376 | Zeitsteuerung HK13 So 12-16
ZeitHK13So16-20 | 3376 | 43377 | Zeitsteuerung HK13 So 16-20
ZeitHK13So20-00 | 3377 | 43378 | Zeitsteuerung HK13 So 20-00
Feiertag01 | 3500 | 43501 | Feiertag 01
Feiertag02 | 3501 | 43502 | Feiertag 02
Feiertag03 | 3502 | 43503 | Feiertag 03
Feiertag04 | 3503 | 43504 | Feiertag 04
Feiertag05 | 3504 | 43505 | Feiertag 05
Feiertag06 | 3505 | 43506 | Feiertag 06
Feiertag07 | 3506 | 43507 | Feiertag 07
Feiertag08 | 3507 | 43508 | Feiertag 08
Feiertag09 | 3508 | 43509 | Feiertag 09
Feiertag10 | 3509 | 43510 | Feiertag 10
Feiertag11 | 3510 | 43511 | Feiertag 11
Feiertag12 | 3511 | 43512 | Feiertag 12
Feiertag13 | 3512 | 43513 | Feiertag 13
Feiertag14 | 3513 | 43514 | Feiertag 14
Feiertag15 | 3514 | 43515 | Feiertag 15
Feiertag16 | 3515 | 43516 | Feiertag 16
Feiertag17 | 3516 | 43517 | Feiertag 17
Feiertag18 | 3517 | 43518 | Feiertag 18
Feiertag19 | 3518 | 43519 | Feiertag 19
Feiertag20 | 3519 | 43520 | Feiertag 20
Ferien01-Start | 3520 | 43521 | Ferien 01 - Beginn
Ferien01-Stop | 3521 | 43522 | Ferien 01 - Ende
Ferien01-HKs | 3522 | 43523 | Ferien 01 - Regelkreise
Ferien02-Start | 3523 | 43524 | Ferien 02 - Beginn
Ferien02-Stop | 3524 | 43525 | Ferien 02 - Ende
Ferien02-HKs | 3525 | 43526 | Ferien 02 - Regelkreise
Ferien03-Start | 3526 | 43527 | Ferien 03 - Beginn
Ferien03-Stop | 3527 | 43528 | Ferien 03 - Ende
Ferien03-HKs | 3528 | 43529 | Ferien 03 - Regelkreise
Ferien04-Start | 3529 | 43530 | Ferien 04 - Beginn
Ferien04-Stop | 3530 | 43531 | Ferien 04 - Ende
Ferien04-HKs | 3531 | 43532 | Ferien 04 - Regelkreise
Ferien05-Start | 3532 | 43533 | Ferien 05 - Beginn
Ferien05-Stop | 3533 | 43534 | Ferien 05 - Ende
Ferien05-HKs | 3534 | 43535 | Ferien 05 - Regelkreise
Ferien06-Start | 3535 | 43536 | Ferien 06 - Beginn
Ferien06-Stop | 3536 | 43537 | Ferien 06 - Ende
Ferien06-HKs | 3537 | 43538 | Ferien 06 - Regelkreise
Ferien07-Start | 3538 | 43539 | Ferien 07 - Beginn
Ferien07-Stop | 3539 | 43540 | Ferien 07 - Ende
Ferien07-HKs | 3540 | 43541 | Ferien 07 - Regelkreise
Ferien08-Start | 3541 | 43542 | Ferien 08 - Beginn
Ferien08-Stop | 3542 | 43543 | Ferien 08 - Ende
Ferien08-HKs | 3543 | 43544 | Ferien 08 - Regelkreise
Ferien09-Start | 3544 | 43545 | Ferien 09 - Beginn
Ferien09-Stop | 3545 | 43546 | Ferien 09 - Ende
Ferien09-HKs | 3546 | 43547 | Ferien 09 - Regelkreise
Ferien10-Start | 3547 | 43548 | Ferien 10 - Beginn
Ferien10-Stop | 3548 | 43549 | Ferien 10 - Ende
Ferien10-HKs | 3549 | 43550 | Ferien 10 - Regelkreise