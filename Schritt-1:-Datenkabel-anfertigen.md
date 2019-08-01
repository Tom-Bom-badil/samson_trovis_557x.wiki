# Ein geeignetes Kabel suchen

Als Datenkabel eignet sich ein altes Netzwerk- oder Telefonkabel mit 8 Pins. Empfohlen wird eine Kabellänge von max. 50 cm; längere Kabel können, müssen aber nicht funktionieren. Vielleicht kann man die Kabellänge durch Beschaltung von RTS/CTS (bzw. DCD/DTR) erhöhen - das habe ich aber nicht ausprobiert.

Das Kabel bei ca. 50 cm abkneifen und abisolieren, danach die Farben der Pins 2, 3, 6 und 7 herausfinden und notieren (Sichtprüfung reicht meist nicht, also möglichst ein Multimeter oder einen Durchgangsprüfer verwenden).

Für den Anschluss an den Adapter ist das Kabel jetzt an die entsprechenden Pins des Adapters anzuklemmen (siehe nächster Abschnitt). Ich selbst verwende hier auf die Breite des Adapters gekürzte Buchsenleisten; für die ersten Gehversuche kann man natürlich auch die Kabel mit dem Adapter direkt verlöten oder Breadboard-Kabel abkneifen anlöten (die Buchsenseite wird benötígt).
 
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

Die Beschaltung Deines TTL-Adapters hängt vom Modell ab und sollte darauf beschriftet sein.

![IMG_4132](https://user-images.githubusercontent.com/20954551/62138968-d8257100-b2e8-11e9-98a6-6bcffd70851e.JPG)

Grundsätzlich ist der Adapter über Masse/GND mit der Masse am Regler zu verbinden. Die Kommunikation läuft dann über eine Kreuzverbindung von jeweils TxD (Transmit Data) auf der einen und RxD (Receive Data) auf der anderen Seite. Vereinfacht gesagt wird also 'Masse' mit 'Masse' und jeweils 'Senden' auf der einen Seite mit 'Empfangen' auf der anderen Seite verbunden - klingt irgendwie logisch, oder?

> Adapter &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;           Trovis  
> TxD ------------> RxD (Pin 3)  
> RxD <------------ TxD (Pin 6)  
> GND ------------- GND (Pin 7) 

![IMG_4138](https://user-images.githubusercontent.com/20954551/62139364-7e717680-b2e9-11e9-9070-c4ba0aed6b4c.jpg)

Wenn man beim Zusammenlöten die einzelnen Pins mit etwas Schrumpfschlauch isoliert und am Ende das ganze mit etwas Elektrikerband umwicklet, könnte das fertige Kabel ungefähr so aussehen:

![IMG_4195](https://user-images.githubusercontent.com/20954551/62194082-66493800-b379-11e9-817c-37c865b30689.JPG)

Anmerkung für die Schnittstellenprofis: Es stehen offensichtlich auch Ready-to-Send (RTS) und Clear-to-Send (CTS) zur Flußsteuerung zur Verfügung. Diese müssen jedoch nicht zwingend beschaltet sein. Falls jemand ausprobiert hat, ob das Auslesen mit Flußsteuerung tatsächlich signifikant schneller ist (was ich bezweifle): Lass mich bitte das Ergebnis wissen!

# Spannungsversorgung des TTL-Apdaters

Für USB-Adapter ist die Sache recht einfach; diese werden über die USB-Schnittstelle mit Strom versorgt.

Für LAN-/WiFi-Adapter verhält sich die Sache ein wenig anders. Beim von mir verwendeten USRIOT-Adapter reichen die +5V am Regler, um diesen mit Strom zu versorgen. Es wird also keine externe Spannungsquelle bzw. Netzteil benötigt.

Dies kann jedoch für andere Adapter (insbesondere solche mit stromhungrigem WiFi) anders sein. **Also hier bitte vorsichtig sein und das Netzteil der Trovis nicht überlasten! Im Zweifelsfall lieber ein externes Netzteil nehmen, als den Regler zu zerstören.**

POE habe ich übrigens noch nicht probiert, da mir noch kein entsprechender Adapter über den Weg gelaufen ist.

# Und wo gehört das Kabel rein?

An der Trovis befindet sich neben der offensichtlichen Frontbuche eine weitere seitliche Buchse (von vorn gesehen: links unten). Hier die Schutzabdeckung abnehmen und das Kabel einstecken.

**An der Frontbuchse funtkioniert das Kabel nicht - nur an der seitlichen Buchse!**

![IMG_4197](https://user-images.githubusercontent.com/20954551/62194178-a4465c00-b379-11e9-855d-5392cece06e7.JPG)

# Test, ob Adapter und Kabel funktionieren (Windows, USB-Version)

Ein guter Test, ob Kabel und Adapter funktionieren, ist unter Windows das kostenlose Trovis-View. Folgendes wird benötigt:

* USB-TTL-Adapter mit dem speziell dafür angefertigten Kabel (siehe Schritt 1),
* [Trovis-View](https://www.samson.de/de/service-support/downloads/trovis-view/) von der Herstellerseite (Achtung, auf die richtige Version für 'Trovis 5500' achten!)

In aktuellen Windows-Versionen (ab Win7) wird ein USB-TTL-Adapter nach dem Einstecken normalerweise automatisch erkannt und eine Schnittstelle 'COMx' (x=nächster freier COM-Port) eingerichtet. Welcher Port verwendet wird, lässt sich über den Gerätemanager ermitteln. Bitte den Port notieren, da wir diesen später noch in Trovis-View brauchen.

Nach der Installation und dem ersten Aufruf von Trovis-View bitte den richtigen Regler und die korrekte Firmware-Version auswählen (notfalls 1x Regler stromlos machen (Sicherung raus und wieder rein - beim Hochfahren zeigt der Regler die Firmware-Version an, z.B. '2.21'). Dann sollte unter Optionen --> Kommunikation --> Anschlusseinstellungen der richtige COM-Port (siehe oben) eingestellt werden.

Über 'Regler auslesen' sollte Trovis-View jetzt Daten erhalten (dauert ca. 40s).




Bei Unix-basierten Systemen (z.B. Rasbian, Debian, Ubuntu etc) kann man sich mit Bordmitteln die virtuelle Schittstelle erstellen (siehe weiter unten).
 
Für Windows liefern einige Adapterhersteller bereits entsprechende Treiber für eine virtuelle Schnittstellen mit (z.B. die Windows-Software VCOM). Hier ist nach Angaben einiger Nutzer zu beachten, dass kein zu hoher COM-Port für die Schnittstelle gewählt wird (bei einem User funktionierte COM14 nicht; nach Umstellung auf COM1 lief dann alles problemlos).

* [VCOM](https://www.usriot.com/e/search/result/?searchid=162#!Downloads) (oder ähnliche Software) 






Nach der Installation der VCOM-Software muß der verwendete Adapter


: Adapter mittels Kabeln mit Regler sowie LAN/USB verbinden, Virtuellen Port COMx erstellen, Trovis View auf COMx einstellen, Regler auslesen --> wenn kein Fehler kommt, ist alles ok).