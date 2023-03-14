Ich habe mich in die Trovis-Thematik eingearbeitet, um den Regler in mein eigenes Smarthome-System einzubinden (smarthomeNG). Mittlerweile sind aber auch viele Anbindungen an andere Systeme erfolgt, daher der Versuch einer Liste hier.

> Sollte ein System fehlen, etwas unvollständig oder falsch sein, bitte [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3) eine Kurzbeschreibung posten - vielen Dank!

## smarthomeNG (dieses Projekt)
* Die Projektbeschreibung startet [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/wiki#wozu-dieses-projekt).

## FHEM
* [Hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298158510) ein ESP-Projekt mit esplink und FHEM-Template, danke an @BOFHELL.
* Eine weitere Anbindung über das bestehende FHEM-Trovis5576-Modul von @Reinerlein ist [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298502301) umrissen (danke an @OevreFlataeker).

## Tasmota / MQTT (ESP)
* Vielen Dank an @TheChatty, der den Tasmota-Programmierer von der Notwendigkeit einer Modbus Bridge überzeugt hat - das Auslesen und Setzen von wichtigen Daten der Trovis ist damit möglich. Bei Bedarf kann auf dem ESP ein Modbus TCP/RTU Gateway gestartet werden, über das sich sogar TrovisView verbinden kann. Projektbeschreibung und Aufbau [hier](https://github.com/TheChatty/SmartESPatMax). Original ModbusBridge-Projekt der Entwickler [hier](https://github.com/arendst/Tasmota/issues/9586), Doku [hier](https://tasmota.github.io/docs/Modbus-Bridge/). Zugehöriges Konfigurationsscript [hier](https://tasmota.github.io/docs/Smart-Meter-Interface/).

## NodeRed
* Matthias A. (@mattt) zeigt [hier](https://www.mikrocontroller.net/topic/346223?page=1#6056058) seine Anbindung an NodeRed - danke!

## Edomi
@edomi-fan hat [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/discussions/6#discussioncomment-5296033) eine detaillierte Beschreibung geposted, wie er die Trovis auch auf einer längeren Strecke an Edomi angebunden hat. Dankeschön!

## HomeAssistant
* @OevreFlataeker scheint seine Trovis nicht nur an FHEM, sondern auch an [HomeAssistant](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1298502301) angebunden zu haben. Nochmal danke für die Beschreibung!
* Eine weitere Kurzbeschreibung per espHome/HomeAssistant von @hcrohland find man [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1325670946) - danke für die Rückmeldung!

## Loxone
* Benjamin Hanke hat auf [seiner Webseite](https://benjaminhanke.de/baublog/technik/smarte-heizungssteuerung-mit-samson-trovis-5573-1-loxone) eine schöne Beschreibung, wie man eine 5573-1 per 0...10V anbindet, die später auch ihren Weg in das [Loxone-Wiki](https://loxwiki.atlassian.net/wiki/spaces/LOX/pages/1560905701/SAMSON+TROVIS+Serie+5500) gefunden hat.
* Ein weiterer Forums-Thread zur seriellen Anbindung findet sich [hier](https://www.loxforum.com/forum/german/software-konfiguration-programm-und-visualisierung/277627-samson-trovis-5578-via-modbus-rtu).

## ioBroker
* [Hier](https://forum.iobroker.net/topic/43672/trovis-5573-1) eine nach meinem Verständnis noch nicht ganz vollständige Anbindung an ioBroker - grundsätzlich scheint es aber zu laufen, es fehlen wohl nur einige Register bzw. Coils.

## openHAB
* @el-totta arbeitet [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/issues/3#issuecomment-1326818785) mit dem Modbus-Binding von openHAB - danke für die Rückmeldung!

## KNX (Masifi Gateway)
* @Masifi aus dem KNX-UF entwirft immer wieder geniale Schaltungen - eine davon ist sein [KNX Modbus-Gateway](https://knx-user-forum.de/forum/%C3%B6ffentlicher-bereich/knx-eib-forum/diy-do-it-yourself/1684146-knx-modbus-gateway). Und @oefchen, ebenfalls aus dem KNX-UF, hat das gute Stück prompt genommen und mit einer 5576 und einer 5579 per RS485-Adapter [zum Laufen gebracht](https://knx-user-forum.de/forum/%C3%B6ffentlicher-bereich/knx-eib-forum/1815748-heizungsregler-samson-trovis-557x-an-knx-gateway-mit-openknx). Das Endergebnis ist zwar noch im Entstehen, aber der aktuelle Stand sieht schon super aus- danke Euch beiden!

## SIMATIC Step7
* @ThomasD hat [hier](https://www.mikrocontroller.net/topic/346223?page=1#4084755) schon vor geraumer Zeit eine S7 an eine 5576 angebunden.

## Wago CODESYS
* @ms4wago teilt [hier](https://www.sps-forum.de/threads/modbus-rtu-750-889-trovis-5579.97677/) die Erfahrungen mit seiner Wago-Anbindung.

