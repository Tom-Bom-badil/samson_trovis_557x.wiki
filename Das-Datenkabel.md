Die (seitliche) serielle Schnittstelle ist wie folgt beschaltet:

Die Bschaltung des TTL-Adapters hängt vom Modell ab und sollte darauf beschriftet sein. Grundsätzlich ist der Adapter über Masse/GND mit der Buchse zu verbinden, die Kommunikation läuft dann über eine Kreuzverbindung von jeweils TxD (Transmit Data) auf der einen und RxD (Receive Data) auf der anderen Seite. Vereinfacht gesagt wird also 'Senden' auf der einen Seite mit 'Empfangen' auf der anderen Seite verbunden - logisch, oder?

`RxD <---\ /-----> RxD`
`TxD ----/ \------ TxD`
`GND ------------- GND`