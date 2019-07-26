Die (seitliche) serielle Schnittstelle am Regler ist wie folgt beschaltet:

> 1 - hier unbenutzt (Gerätebus)  
> 2 - +5V  
> 3 - RxD  
> 4 - hier unbenutzt (CTS)  
> 5 - hier unbenutzt (DTR)  
> 6 - TxD  
> 7 - GND  
> 8 - hier unbenutzt (Gerätebus)

Die Beschaltung des von Dir gekauften TTL-Adapters hängt vom Modell ab und sollte darauf beschriftet sein.

Grundsätzlich ist der Adapter über Masse/GND mit der Masse am Regler zu verbinden. Die Kommunikation läuft dann über eine Kreuzverbindung von jeweils TxD (Transmit Data) auf der einen und RxD (Receive Data) auf der anderen Seite. Vereinfacht gesagt wird also 'Masse' mit 'Masse' und jeweils 'Senden' auf der einen Seite mit 'Empfangen' auf der anderen Seite verbunden - klingt irgendwie logisch, oder?

> Adapter &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;           Trovis  
> TxD ------------> RxD  
> RxD <------------ TxD  
> GND ------------- GND  

Für die Schnittstellenprofis: Es stehen auch die Signale Ready-to-Send (RTS) und Clear-to-Send (CTS) zur Flußsteuerung zur Verfügung. Diese müssen jedoch nicht zwingend beschaltet sein. Falls jemand ausprobiert hat, ob das Auslesen mit Flußsteuerung tatsächlich signifikant schneller ist (was ich bezweifle): Lass mich bitte das Ergebnis wissen!

Um für einen bestimmten Adapter also die Beschaltung des Kabels auszutüfteln, geht man also wie folgt vor:


# Spannungsversorgung des TTL-Apdaters

Für USB-Adapter ist die Sache recht einfach; diese werden über die USB-Schnittstelle mit Strom versorgt.

Für LAN-/WiFi-Adapter verhält sich die Sache ein wenig anders. Beim von mir verwendeten USRIOT-Adapter reichen die +5V am Regler, um diesen mit Strom zu versorgen. Es wird also keine externe Spannungsquelle bzw. Netzteil benötigt.

Dies kann jedoch für andere Adapter (insbesondere solche mit stromhungrigem WiFi) anders sein. **Also hier bitte vorsichtig sein und das Netzteil der Trovis nicht überlasten! Im Zweifelsfall lieber ein externes Netzteil nehmen, als den Regler zu zerstören.**

POE habe ich übrigens noch nicht probiert, da mir noch kein entsprechender Adapter über den Weg gelaufen ist.

