Die (seitliche) serielle Schnittstelle am Regler ist wie folgt beschaltet:

Die Beschaltung des TTL-Adapters hängt vom Modell ab und sollte darauf beschriftet sein. Grundsätzlich ist der Adapter über Masse/GND mit der Buchse zu verbinden, die Kommunikation läuft dann über eine Kreuzverbindung von jeweils TxD (Transmit Data) auf der einen und RxD (Receive Data) auf der anderen Seite. Vereinfacht gesagt wird also 'Senden' auf der einen Seite mit 'Empfangen' auf der anderen Seite verbunden - logisch, oder?

> Adapter           Trovis  
> TxD ------------> RxD  
> RxD <------------ TxD  
> GND ------------- GND  

Für die Schnittstellenprofis: Es stehen auch die Signale Ready-to-Send (RTS) und Clear-to-Send (CTS) zur Flußsteuerung zur Verfügung. Diese müssen jedoch nicht zwingend beschaltet sein. Falls jemand ausprobiert hat, ob das Auslesen mit Flußsteuerung tatsächlich signifikant schneller ist (was ich bezweifle): Lass mich bitte das Ergebnis wissen!

Um für einen bestimmten Adapter also die Beschaltung des Kabels auszutüfteln, geht man also wie folgt vor:

