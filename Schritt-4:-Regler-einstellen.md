# Reglereinstellungen

An der Trovis sind nur wenige Einstellungen vorzunehmen:

1. Mit einer Büroklammer den kleinen Schalter betätigen, um auf die Einstellungsebene zu kommen.
2. Schlüsselzahl `1732` eingeben.
3. Nach rechts zu `CO6` (Modbus-Einstellungen) laufen und Drehtaste drücken.

- CO6 --> F01 auf `1` stellen (=Modbus aktiv)
- CO6 --> F02 auf 0 belassen (keine 16bit-Adressierung)
- CO6 --> F03 auf 0 setzen (=Modemfunktion deaktivieren)

Nun zurück zur Hauptebene, dann:

- PA6 --> Stationsadresse (ST.-NR.) von 255 auf 247 ändern
- PA6 --> Baudrate (BAUD) auf 19200 ändern

Alle relevanten Modbus-Einstellungen sind damit gemacht.