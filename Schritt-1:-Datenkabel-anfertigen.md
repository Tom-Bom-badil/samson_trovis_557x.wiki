# Ein geeignetes Kabel suchen

Als Datenkabel eignet sich ein altes Netzwerk- oder Telefon-/Faxkabel mit 8 Pins aus der 'Grabbelkiste' (die etwas kleineren RJ11-Telefon-Stecker lassen sich besser bzw. haltbarer 'einclipsen' als ein RJ45 Netzwerkkabel, beide funktionieren aber). Empfohlen wird eine Kabellänge von max. 50 cm; längere Kabel können, müssen aber nicht funktionieren.

Das Kabel bei ca. 50 cm abkneifen und abisolieren, danach die Farben der Pins 2, 3, 6 und 7 herausfinden und notieren (Sichtprüfung reicht meist nicht, also möglichst ein Multimeter oder einen Durchgangsprüfer verwenden).

Für den Anschluss an den Adapter ist das Kabel jetzt an die entsprechenden Pins des Adapters anzuklemmen (siehe nächster Abschnitt). Ich selbst verwende hier gekürzte Buchsenleisten; für die ersten Gehversuche kann man natürlich auch die Kabel mit dem Adapter direkt verlöten, freifliegend verkabeln oder ein Breadboard-Kabel anlöten (die --> Buchsenseite wird benötigt).
 
![kabel1](https://user-images.githubusercontent.com/20954551/62137041-921ade00-b2e5-11e9-8906-b1c2cca2d2dc.png)

# Die Beschaltung

Die (seitliche) serielle Schnittstelle am Regler ist wie folgt belegt:

> 1 - hier unbenutzt (Gerätebus)  
> 2 - +5V  
> 3 - RxD  
> 4 - hier unbenutzt (CTS)  
> 5 - hier unbenutzt (DTR)  
> 6 - TxD  
> 7 - GND  
> 8 - hier unbenutzt (Gerätebus)

Wie man sieht, werden nur 4 der 8 Leitungen benutzt - ich empfehle, die anderen abzukneifen, um später keine versehentlichen Kurzschlüsse zu erzeugen:

![IMG_4137](https://user-images.githubusercontent.com/20954551/62138725-69e0ae80-b2e8-11e9-92b7-6b1bfcfe5f91.png)

Die Beschaltung Deines TTL-Adapters hängt vom Modell ab und sollte darauf beschriftet sein. Sofern der Adapter einen Jumper besitzt, mit dem man zwischen 5V und 3.3V umschalten kann (dies ist oft bei USB-Adaptern der Fall), so empfehle ich, diesen noch auf 3.3V zu stellen.

![IMG_4132](https://user-images.githubusercontent.com/20954551/62138968-d8257100-b2e8-11e9-98a6-6bcffd70851e.JPG)

Grundsätzlich ist der Adapter über Masse/GND mit der Masse am Regler zu verbinden. Die Kommunikation läuft dann über eine Kreuzverbindung von jeweils TxD (Transmit Data) auf der einen und RxD (Receive Data) auf der anderen Seite. Vereinfacht gesagt wird also 'Masse' mit 'Masse' und jeweils 'Senden' auf der einen Seite mit 'Empfangen' auf der anderen Seite verbunden - klingt irgendwie logisch, oder?

> Adapter &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;           Trovis  
> TxD ------------> RxD (Pin 3)  
> RxD <------------ TxD (Pin 6)  
> GND ------------- GND (Pin 7) 

_Allgemeiner Hinweis:_ Bei Einsatz einer externen Spannungsversorgung ist trotzdem GND auf beiden Seiten zu verbinden (+5V NICHT verbinden, nur GND - [siehe hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/discussions/12#discussioncomment-7806185))!!!

_Hinweis für die 5573:_ Gemäß User TheStig müssen bei der 5573 auf Reglerseite statt Pins 3+6 die beiden äußeren Pins 1+8 für RxD/TxD verwendet werden. Auch muss dort die Modemfunktion an sich UND die automatische Modemkonfiguration abgeschaltet werden. Weiteres dazu [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py/1390281-trovis-557x-heizungsregler-plugin?p=1684638#post1684638) und [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py/1390281-trovis-557x-heizungsregler-plugin?p=1685113#post1685113). Danke an @theMPstig für das geduldige Herantasten an die Lösung!

![62139364-7e717680-b2e9-11e9-9070-c4ba0aed6b4c](https://user-images.githubusercontent.com/20954551/62523147-7490cb80-b833-11e9-8d51-4e86006979ea.jpg)

_Achtung: Bei USB-Adaptern ist der Anschluss von Vcc/+5V nicht erforderlich, da diese über die USB-Buchse des Rechners gespeist werden. Wer seinen LAN/WiFI-Adapter durch den regler versorgen will, sollte bitte erst die Hinweise unter 'Spannungsversorgung' weiter unten lesen._

Wer auf Nummer sicher gehen will, verschließt noch die nicht benutzten Löcher an der Buchsenleiste und entfernt die nicht benötigten Kontakte am Adapter (siehe Foto) - dann ist das Kabel sogar verpolsicher und kann nur in eine Richtung aufgesteckt werden.

Wenn man vor dem Anlöten der Pins etwas Schrumpfschlauch über das Kabel gezogen hat und am Ende alles mit etwas Elektrikerband umwickelt, könnte das fertige Kabel ungefähr so aussehen:

![IMG_4195](https://user-images.githubusercontent.com/20954551/62194082-66493800-b379-11e9-817c-37c865b30689.JPG)

Zur Befestigung bietet sich die rechte Seite des Reglers an (das Kabel ist lang genug) - ein kleines Gehäuse, das mit doppelseitigem Klebeband befestigt wird, reicht völlig aus, um Kurzschlüsse durch freiliegende Pins zu verhindern.

_Anmerkung für die Schnittstellenprofis: Es stehen offensichtlich auch Ready-to-Send (RTS) und Clear-to-Send (CTS) zur Flußsteuerung zur Verfügung. Diese müssen jedoch nicht zwingend beschaltet sein. Falls jemand ausprobiert hat, ob das Auslesen mit Flußsteuerung tatsächlich signifikant schneller ist (was ich bezweifle): Lass mich bitte das Ergebnis wissen!_

# Spannungsversorgung des TTL-Apdaters

Für USB-Adapter ist die Sache recht einfach; diese werden über die USB-Schnittstelle mit Strom versorgt.

Für LAN-/WiFi-Adapter verhält sich die Sache ein wenig anders. Beim von mir verwendeten USRIOT-Adapter reichen die +5V (Pin 2) am Regler, um diesen mit Strom zu versorgen. Es wird also keine externe Spannungsquelle bzw. Netzteil benötigt.

Dies kann jedoch für andere Adapter (insbesondere solche mit stromhungrigem WiFi) anders sein. **Also hier bitte vorsichtig sein und das Netzteil der Trovis nicht überlasten! Im Zweifelsfall lieber ein externes Netzteil nehmen, als den Regler zu zerstören.**

POE habe ich übrigens noch nicht probiert, da mir noch kein entsprechender Adapter über den Weg gelaufen ist.

# Und wo gehört das Kabel rein?

An der Trovis befindet sich neben der offensichtlichen Frontbuchse eine weitere seitliche Buchse (von vorn gesehen: links unten). Hier die Schutzabdeckung abnehmen und das Kabel einstecken.

**An der Frontbuchse funktioniert das Kabel nicht - nur an der seitlichen Buchse!**

![IMG_4197](https://user-images.githubusercontent.com/20954551/62194178-a4465c00-b379-11e9-855d-5392cece06e7.JPG)