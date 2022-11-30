> **Hinweis 1:** Hier werden zwei neue Adapter vorgestellt. Die obere Variante (USR-K7) erfordert einiges an Löterfahrung.<br/><br/>Wer sich das nicht zutraut, aber seine Trovis trotzdem per Handy bedienen will: Die [untere Variante](https://github.com/Tom-Bom-badil/samson_trovis_557x/wiki/Nachtrag:-Weitere-von-mir-getestete-Adapter#usr-tcp232-e2) (USR-TCT232-**E2**) funktioniert im Grunde wie in der Komplettanleitung dieses Wiki's mit dem 'alten' USR-232-**T2** beschrieben und ist eher für den Elektroniklaien geeignet.


> **Hinweis 2:** Man weiß nie, wer wann wie warum bei dieser Art von Elektronik nach Hause telefoniert - ich empfehle daher, den Internetzugriff für die IP-Adresse des Adapters im Router auf 'gesperrt' zu setzen. Internetzugriff wird bei allen mir bisher bekannten Umsetzungen nicht benötigt.


# USR-K7

## Einleitung

Nachdem ich 3 Jahre lang die Trovis über den USR-TCP232-T2 angebunden hatte, bin ich nun auf den USR-K7 umgestiegen.

  * Vorteile:
    * Er ist extrem klein und kompakt - mehr als 50% der Größe nimmt eine Standard-LAN-Buchse ein. Durch die geringe Größe habe ich den Adapter bei mir im Produktivsystem mittlerweile im Kleinspannungsteil innerhalb des Trovis-Gehäuses verbaut (Sensorseite - _Achtung, Nachbauer: Den Adapter komplett mit Isolierband versehen, um versehentliche Kurzschlüsse durch das Metallgehäuse des LAN-Anschlusses zu verhindern! Netzspannung aus!_).<br/><br/>
    * Der Adapter beherrscht sowohl das serielle ModbusRTU, als auch ModbusTCP (dank eingebautem RTU->TCP-Konverter).<br/> Zwischen beidem kann jederzeit ohne Umverkabelung per Webkonfiguration umgeschaltet werden. Virtuelle Schnittstellen wie VCom, socat oder mbusd können somit bei Einsatz von Modbus TCP-Software entfallen (z.B. TrovisView, die Trovis-Handy-Apps von Samson sowie die meisten Standard-Modbus-Plugins von gängiger Smarthome-Software).<br/> Die Software verbindet sich direkt und ohne Umwege auf den Adapter per ModbusTCP - und das von bis zu 8 verschiedenen Stellen bzw. Softwares gleichzeitig.

  * Nachteile:
    * Das Modul ist eigentlich ein 'embedded' Modul zur Integration in größere Schaltungen und Leiterplatten. Es verwendet bei den Anschlusspins ein Rastermaß von 2,03 statt der üblichen 2,54 mm. Das macht das Löten etwas fummelig, und da man auch keine Standard-Lochrasterplatinen verwenden kann, ist präzises Löten gefragt (gute Lötkenntnisse sind somit von Vorteil).<br/><br/>
    * **WICHTIG!** Das Modul erwartet eine Eingangsspannung von 3.0-3.6V und verfügt über keinerlei Überspannungsschutz. Der direkte Anschluss an die 5V der Trovis ZERSTÖRT (!!) das Modul. Um es trotzdem über die Trovis mit Spannung zu versorgen, verwende ich einen separaten 3V3-Stepdown Spannungswandler, der die 5V in 3,3V umwandelt. Die Kosten für solch einen Spannungswandler liegen bei unter einem Euro.<br/><br/>![a](https://user-images.githubusercontent.com/20954551/204086704-15161c5b-09d0-4a12-b94e-e277bd50de14.png)

* **Schritt 1:** Adapter vorbereiten<br/><br/>
Im ersten Schritt wird die Buchsenleiste zurechtgeschnitten (6 Pins breit). Ich empfehle, die später nicht benötigten Anschlüsse 2 und 6 an der Buchsenleiste zu entfernen (mit der Zange herausziehen, siehe übernächstes Bild).<br/><br/> Weiterhin werden am Adapter die unbenutzen Pins abgeschnitten (komplette obere Reihe, links/rechts in der unteren Reihe) und der Adapter 1x mit Isolierband umwickelt, damit die noch stehenden, später umgebogenen Pins nicht aus Versehen an den Stümpfen der abgeschnittenen Pins einen Kurzschluss erzeugen (das Isolierband kann dabei über die noch stehenden Pins gezogen und die Pins durchgestochen werden):<br/><br/>
![0a](https://user-images.githubusercontent.com/20954551/204057877-4c8c5543-7241-4efe-8f53-30daea09772b.JPG)<br/><br/>Im nächsten Schritt wird die vorbereitete Buchsenleiste mit einem PVC-fähigen Kleber (ich hatte z.B. noch Dachrinnenkleber herumzuliegen) an den Adapter geklebt.<br/><br/>Nachdem der Kleber trocken ist, werden die Anschlüsse der Buchsenleiste in Richtung der Pins etwas justiert und die 3 Pins für Masse, RxD und TxD mit einem Schraubenzieher vorsichtig darauf gebogen (Pin 3V3 bleibt noch stehen, +5V an der Buchsenleiste sollte für einfacheres Löten etwas nach außen und oben gebogen werden). Danach werden Masse, RxD und Txd von Adapter und Buchse verlötet:<br/><br/>![0b](https://user-images.githubusercontent.com/20954551/204092910-2de94f12-b2fb-4a04-8fee-ba071f9c9d2f.JPG)<br/><br/>Nun werden 3 Drähte auf der Unterseite des Adapters an +5V (Buchsenleiste, hier rot), Masse (Buchsenleiste+Pin, hier schwarz) und 3V3 (stehendes Pin am Adapter, hier orange) angelötet.<br/><br/>Danach das 3V3 Pin ebenfalls umbiegen - ich empfehle nach OBEN, also in die andere Richtung als die bisherigen Pins. Die Drähte nun ordentlich anordnen und gemeinsam auf die Oberseite des Adapters führen. Eine weitere stramme Umwicklung mit Isolierband fixiert den Aufbau.<br/><br/>Die Drähte können jetzt gekürzt und an den Spannungswandler angelötet werden - dieser wird mit doppelseitigem Klebeband auf der Oberseite des Adapters befestigt:<br/><br/>
![6](https://user-images.githubusercontent.com/20954551/204086784-b0076e60-472f-47ff-87f7-c209b20331ec.JPG)

> Hinweis: Ganz am Ende sollte eine weitere straffe "Komplettumwicklung" mit Isolierband den Spannungswandler mechanisch fixieren und den gesamten Aufbau elektrisch isolieren. Vorher jedoch alles in Schritt 3 testen, der Spannungswandler zeigt z.B. seine Funktion über LED's an.

* **Schritt 2:** Kabel wie oben für den TCP232-T2 beschrieben anfertigen.

* **Schritt 3:** Adapter in Betrieb nehmen<br/><br/>Die Trovis über das angefertigte Kabel mit dem Adapter verbinden und das Netzwerkkabel in den Adapter stecken. Das Handy auf feste IP '192.168.0.111' einstellen und im Handy-Browser die '192.168.0.7' aufrufen (Werkseinstellung des K7).<br/><br/>![IMG_8489](https://user-images.githubusercontent.com/20954551/204097385-37ecf350-3f1a-434c-93ce-adc4192e2fe2.PNG)<br/><br/>Standardpasswort ist admin/admin, im zweiten Menü wird der Adapter nun in das lokale Netz geholt:<br/><br/>![IP-Einstellungen](https://user-images.githubusercontent.com/20954551/204082267-76f31623-a769-4549-b796-13709ea8efa9.png)<br/><br/>Nach einem Neustart ist der Adapter im Netzwerk erreichbar (Handy kann also wieder auf DHCP gestellt werden). Jetzt wird wahlweise serieller Modbus (ModbusRTU, Standardport 8234) oder Netzwerk-Modbus (ModbusTCP, Standardport 502) eingestellt:<br/><br/>
![RTU](https://user-images.githubusercontent.com/20954551/204083055-99a252c2-86d8-46c7-a0b3-a2190835d75e.png)<br/><br/>
![TCP](https://user-images.githubusercontent.com/20954551/204082897-4727e815-6cda-4892-bd04-6afbf00e8f6c.png)

* **Schritt 4:** Testverbindung<br/><br/>TrovisView sollte jetzt per VCom (ModbusRTU) oder direkt (ModbusTCP) eine Verbindung herstellen können. Bei ModbusTCP kann die Verbindung auch vom Handy oder Tablet mit der 'Trovis 55Pro'-App hergestellt werden:<br/><br/>
![TrovisView](https://user-images.githubusercontent.com/20954551/204084893-f38e0643-18a6-4996-bd11-58ee2e203620.png)<br/><br/>**Der Adapter ist jetzt betriebsbereit.**

> Hinweis 1: TCP-Adapter werden in VCom nicht gefunden, es kann somit ohne Umschaltung auf seriell keine zusätzliche Schnittstelle COMx bereitgestellt werden. Die Umschaltung ist jederzeit per Web-Config des Adapters möglich. Wer den VCom-Busmonitor im TCP-Betrieb vermisst - die moderneren Adapter wie der K7 haben dafür in der Web-Config einen Menüpunkt "Web to serial".

> Hinweis 2: 55Pro hat leider seit Einführung des Apple 'Dark Mode' kein Update erhalten. Die Bildschirme sind aufgrund der Farbgebung extrem schlecht lesbar. Unter Android scheint nach wie vor alles ok zu sein - wenn mir jemand 'schöne' Screenshots von seinem Android-Gerät schickt, baue ich die hier gern ein (Danke im Voraus!).

<br/><br/>
## USR-TCP232-E2

![groessenvergleich](https://user-images.githubusercontent.com/20954551/204088400-cf688abc-2445-45d4-b1e3-c82531f0cd2c.png)

Der E2 ist der bisher größte von mir ausprobierte Adapter. Er ist 3x so groß wie der K7 und passt deswegen kaum in das Gehäuse der Trovis (nur, wenn dort sehr wenige Sensoren angebunden sind). Wer damit kein Problem hat, erhält gegenüber dem T2 alle Vorteile des K7, und noch einige mehr:

  * Vorteile:<br/><br/>
    * Der E2 ist durch die werksseitig verlötete Stiftleiste so einfach zu installieren wie der T2 - notfalls sogar "freifliegend" (siehe Bild unten, der elektrische Anschluss des ersten Adapters war mit dem bereitliegenden Stecker hier in unter 2 Minuten erledigt).<br/><br/>
    * Der E2 kann mit 3V3 ODER 5V gespeist werden (Anschluss an die Trovis Versorgungsspannung ohne extra Step-Down-Modul und Löten wie beim K7).<br/><br/>
    * Der E2 beherrscht wie der K7 sowohl klassisches ModbusRTU als auch ModbusTCP samt RTU -> TCP Konverter.<br/><br/>
    * Und der Knaller (für Trovis-Tüftler interessant): Der E2 hat 2(!) separate serielle Anschlüsse, die unabhängig voneinander konfiguriert werden können. Man kann also zwei Kabel fertigen, eins für Serial0 ModbusTCP konfigurieren und eins für Serial1 ModbusRTU. Durch einfaches Umstecken des Kabels an der Trovis kann man quasi in Sekunden von RTU auf TCP wechseln, ohne den Adapter wie beim K7 im Webinterface umstellen zu müssen.<br/><br/>![nahansicht1](https://user-images.githubusercontent.com/20954551/204090312-789f01c3-a708-4b4a-b4ea-828782873df0.png)<br/><br/>![ttl1](https://user-images.githubusercontent.com/20954551/204090323-4343fea4-ea11-4ac8-8930-c32841d8cef0.png)<br/><br/>
    * Der E2 verfügt im Webinterface über eine Update-Funktion für Firmware, die es auf allen anderen von mir eingesetzten Adaptern nicht gibt. Ob es auch passende Firmware dafür gibt, muss ich noch herausfinden.<br/><br/>![update](https://user-images.githubusercontent.com/20954551/204090607-956cc516-6fd9-406c-8fba-1bf203a9fb24.png)<br/><br/>
    * Noch unbestätigt: Der E2 verfügt über ein nicht detailliert dokumentiertes "RS485" Pin. Es ist also vorstellbar, dass er nicht nur TTL/UART, sondern auf mindestens einem der Anschlüsse auch RS485 beherrscht. (ToDo)

Die Vorgehensweise beim Anschluss dieses Adapters ist wie beim T2 (Schritt 1-6 oben im Wiki). Die Inbetriebnahme erfolgt wie oben bereits beim K7 beschrieben. Daher hier nicht noch einmal eine separate Anleitung dafür.