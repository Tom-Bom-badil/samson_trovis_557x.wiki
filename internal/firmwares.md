Stand: 18. November 2026

# **SAMSON TROVIS 5500 - Konsolidierung verschiedener Quellen**

Siehe auch: [SAMSON-Firmwareübersicht und Handbücher](https://leusch.samsongroup.com/de/downloads/firmware/?utm_source=chatgpt.com).

## **1. Dokumentierte Regler und Untermodelle**

Die Firmwarestände beziehen sich auf die neuesten Handbuchversionen.

| Reglertyp  | Untermodell         | Unterscheidungsmerkmale                                            | Firmwarestand |
| ---------- | ------------------- | ------------------------------------------------------------------ | ----:|
| **5573**   | 5573-000x (5573-0)  | Symboldisplay                                                      | 3.09 |
| **5573-1** | 5573-100x (5573-10) | Grafikdisplay mit Klartextanzeige                                  | 3.10 |
|            | 5573-110x (5573-11) | Grafikdisplay, zusätzliche M-Bus-Schnittstelle für bis zu 3 Zähler | 3.05 |
| **5575**   | 5575-000x           | Hintergrundbeleuchtung, Gerätebus                                  | 2.63 (EOL) |
|            | 5575-001x           | Wie 000x, zusätzlicher Pumpenausgang                               | 2.63 (EOL) |
|            | 5575-002x           | Ohne Hintergrundbeleuchtung und Gerätebus                          | 2.63 (EOL) |
| **5576**   | -                   | Keine weiteren Untermodelle im geprüften Handbuch ausgewiesen      | 2.63 (EOL) |
| **5578**   | -                   | Grafikdisplay, klassische Gerätegeneration                         | 2.63 (EOL) |
| **5578-E** | 5578-1113           | Eine RS-485-Schnittstelle für Modbus RTU und Gerätebus             | 3.11 |
|            | 5578-1114           | Zwei getrennte RS-485-Schnittstellen                               | 3.11 |
|            | 5578-1115           | Zwei getrennte RS-485-Schnittstellen, neuere Hardwaregeneration    | 3.11 |
| **5579**   | -                   | -                                                                  | 2.63 (EOL) |


## **2. Dokumentierte Firmware-Einschränkungen**

Die Einschränkungen beziehen sich auf die neuesten Handbuchversionen.

| Modell                  | Firmware             | Einschränkung                                                                                |
| ----------------------- | -------------------- | -------------------------------------------------------------------------------------------- |
| **5573-110x / 5573-11** | 3.06.xx              | Explizit nicht funktionsfähig                                                                |
|                         | 3.08.xx und 3.09.xx  | Explizit ausgeschlossen                                                                      |
|                         | 3.10.xx              | Keine eindeutige Freigabe für dieses Untermodell nachgewiesen                                |
| **5578-1113**           | 2.64, 2.66, 3.07.xx  | In der Kompatibilitätsmatrix ausdrücklich ausgeschlossen                                     |
| **5578-1114**           | 2.50, 2.51, 2.61     | In der Kompatibilitätsmatrix ausdrücklich ausgeschlossen; Unterstützung ab 2.62 dokumentiert |
| **5578-1115**           | Vor 3.07.xx          | In der Kompatibilitätsmatrix ausdrücklich ausgeschlossen                                     |
| **5575-002x**           | Gerätebus-Funktionen | Hardwarebedingt nicht nutzbar, unabhängig vom Firmwarestand                                  |

## **3. Konsolidierte Firmware-Änderungshistorie**

Die Historie wurde aus den die neuesten Handbuchversionen zusammengetragen und konsolidiert.

| Neue Version | Vorgänger | Liste der Änderungen |
|:---|:---|:---|
| **1.71** | 1.70 | **5575, 5576, 5579:**<ul><li>Fehlermeldung „Err 2 – Werkseinstellung gelesen“ wird nicht mehr angezeigt.</li><li>Einzelne Fehlermeldungen zur Weiterleitung über Gerätebus auswählbar.</li></ul> |
| **1.82** | 1.71 / 1.80 | **5573:**<ul><li>Interne Änderungen (gegenüber 1.80).</li></ul>**5575, 5576, 5579:**<ul><li>Abgebrochene Estrichtrocknung über Temperaturhalte oder Temperaturabbauphase fortsetzbar.</li><li>Einstellbare Haltezeit der Desinfektionstemperatur.</li><li>Gesamtregler-Freigabe über Binäreingang.</li></ul> |
| **1.90** | 1.82 | **5575, 5573:**<ul><li>Vier-Punkte-Heizkennlinie bei Anlagen 3.x konfigurierbar.</li></ul>**5576, 5579:**<ul><li>Neue Anlagen 14.1–14.3 mit Pufferspeicher, Trinkwasserspeicher und optionalem Solarkreis.</li><li>Maximaler Vorlaufsollwert durch zwei aufeinanderfolgende analoge Bedarfsanforderungen anforderbar.</li></ul>**5573:**<ul><li>Einstellbare Überhöhung bei 0–10-V-Anforderung des maximalen Vorlaufsollwerts (`CO1 → F18`).</li><li>Unterstützung eines optionalen Modbus-Gateways.</li></ul> |
| **1.95** | 1.90 | **5573, 5575, 5576, 5579:**<ul><li>Vorrangschaltung mit Inversregelung und Absenkbetrieb unabhängig vom Zeit- und Temperaturverhalten einstellbar.</li></ul>**5573, 5576, 5579:**<ul><li>Externe Wärmeanforderung bei Unterversorgung über `CO1 → F20`.</li></ul> |
| **2.00** | 1.95 | **5575, 5576, 5579:**<ul><li>Neue Anlage 10.5.</li><li>Gerätebus-Bedarfsanforderung nachgeschalteter Regler wahlweise in Rk1 und/oder Rk2 verarbeitbar.</li></ul>**5573, 5575, 5576, 5579:**<ul><li>Grenzschalter für Schleichmengenbegrenzung alternativ an RüF1 anschließbar.</li></ul>**5576, 5579:**<ul><li>Parameter „Kesselpumpe aus“ durch „Schaltdifferenz“ ersetzt.</li></ul> |
| **2.12** | 2.00 | **5573, 5575, 5576, 5579:**<ul><li>Neue Anlage 11.6.</li><li>Kälteregelung mit Wirkrichtungsumkehr und Rücklauftemperatur-Minimalbegrenzung in Rk1/Rk2.</li></ul>**5573, 5576, 5579:**<ul><li>Variabler Übertragungsbereich bis 130 °C für die 0–10-V-Bedarfsverarbeitung.</li></ul> |
| **2.13** | 2.12 | **5573, 5575, 5576, 5579:**<ul><li>Vorrangschaltung bei Anlage 4.5 getrennt für Rk1, Rk2 oder beide Heizkreise aktivierbar.</li></ul>**5573, 5576, 5579:**<ul><li>Neue ladefortschrittsabhängige Drehzahlregelung der Ladepumpe.</li></ul> |
| **2.14** | 2.13 | **5576, 5579:**<ul><li>Volumen- und Leistungsbegrenzung über Zählerbus zusätzlich in Rk2 möglich.</li></ul>**5573:**<ul><li>Binäreingänge BE1/BE2 können Störmeldungen bei geöffnetem oder geschlossenem Zustand ausgeben.</li></ul>**5575:**<ul><li>Kälteregelung auch ohne Außensensor möglich.</li></ul> |
| **2.20** | 2.14 | **5573, 5575, 5576, 5579:**<ul><li>Neue Pufferspeicheranlagen 16.x.</li><li>Estrichtrocknung wird bei Vorlauftemperaturabweichungen nicht mehr abgebrochen.</li></ul> |
| **2.24** | 2.20 | **5578:**<ul><li>Neue Anlagen 1.9-1 und 1.9-2.</li></ul>**5573, 5576, 5579:**<ul><li>Interne Änderungen.</li></ul>**5573-1:**<ul><li>Interne Änderungen gemäß eigenem Versionsverlauf.</li></ul> |
| **2.26** | 2.24 / 2.20 | **5573, 5573-1, 5576, 5578, 5579:**<ul><li>Außentemperatur kann über 0–10-V-Signal empfangen und gesendet werden.</li></ul>**5573-1, 5578:**<ul><li>Neue Störmeldefunktion `CO5 → F07`.</li></ul>**5575:**<ul><li>Interne Änderungen (gegenüber 2.20).</li></ul> |
| **2.28** | 2.26 | **5573, 5573-1, 5575, 5576, 5578, 5579:**<ul><li>Neue Anlage 11.5.</li></ul>**5573-1, 5578:**<ul><li>Alarm- und Ereignislisten mit jeweils bis zu 100 Meldungen.</li></ul> |
| **2.30** | 2.28 | **5573, 5573-1, 5578:**<ul><li>Unterstützung von PTC- und Ni-1000-Sensoren zusätzlich zu Pt-1000.</li></ul> |
| **2.41** | 2.28 / 2.30 | **Alle betroffenen Modelle (5573, 5573-1, 5575, 5576, 5578, 5579):**<ul><li>Erweiterte Pufferspeicherregelung.</li><li>Rücklauftemperaturabhängige SLP-Steuerung (`CO1 → F22`).</li><li>Neue Pufferladeparameter: minimaler Sollwert, Ladeende, Ladetemperaturüberhöhung, Ladepumpennachlauf und maximale Puffertemperatur.</li><li>Einschränkungen beim Minimodul 1400-7436 dokumentiert.</li></ul>**5573, 5573-1, 5576, 5578, 5579:**<ul><li>Neue Spreizungsregelung (`CO1 → F23`) für Anlagen 1.0 und 16.0.</li><li>Invertierbare Analogausgänge und Nullpunktverschiebung, modellabhängig unter unterschiedlichen CO5-Funktionsblöcken.</li></ul>**5578:**<ul><li>Neue Pufferspeicheranlagen 3.9, 5.9, 17.1 und 17.8.</li><li>E-Heizpatrone (`CO4 → F23`).</li><li>Rücklauftemperatur-Grenzwert zur oberen Puffereinschichtung (`PA4 → P21`).</li></ul>**5573-1, 5578:**<ul><li>Anzeige beschalteter, nicht relevanter Sensoreingänge unter „Sonderwerte“.</li></ul>**5573-1, 5575, 5576, 5578, 5579:**<ul><li>Hinweis auf Nichtverfügbarkeit des Raumleitgeräts TROVIS 5570.</li></ul> |
| **2.45** | 2.41 | **5573, 5573-1, 5575, 5576, 5578, 5579:**<ul><li>Bei aktivem Kaltladeschutz Ventilstellung zwischen 1 und 100 % einstellbar, Werkseinstellung 10 %.</li></ul> |
| **2.48** | 2.45 | **5573, 5573-1, 5575, 5576, 5578, 5579:**<ul><li>Interne Änderungen.</li></ul> |
| **2.50** | — | **5578-E:**<ul><li>Erste in der 5578-E-Versionshistorie aufgeführte Firmwaregeneration.</li><li>Kein gesonderter Änderungseintrag gegenüber einer älteren Version dokumentiert.</li></ul> |
| **2.51** | 2.48 / 2.50 | **5573, 5573-1, 5575, 5576, 5578, 5579:**<ul><li>Bedeutung von `CO1/CO2/CO3 → F02` geändert: `F02 - 1` aktiviert die witterungsgeführte Regelung.</li><li>SF1 zusätzlich für das Beenden der Pufferspeicherladung relevant.</li><li>Entladeschutz für Trinkwasser- und Pufferspeicher.</li><li>Separate Temperaturüberhöhung für Fußbodenheizkreise.</li><li>Heizkreise als reine Bedarfsverarbeitungskreise konfigurierbar.</li><li>Verlegung der Einstellung des 0–10-V-Übertragungsbereichs in CO5.</li><li>Werkseinstellung der Heizkennlinie 1,2 beziehungsweise 0,5 bei Fußbodenheizung.</li><li>Werkseinstellung der maximalen Vorlauftemperatur 70 °C.</li><li>Verzögerte Außentemperaturanpassung in 0,1-°C-Schritten einstellbar.</li></ul>**5573-1, 5576, 5578, 5579:**<ul><li>Estrichtrocknung wird nach Stromausfall fortgesetzt.</li><li>Leistungsabhängige Rücklauftemperaturbegrenzung dokumentiert (5573-1 nur 5573-11).</li><li>Werkseinstellung WMZ-Modus „kont.“ beziehungsweise „CONT“.</li></ul>**5573-1, 5578:**<ul><li>Betriebsstatusanzeige der Trinkwassererwärmung.</li><li>Bereinigtes Gesamtanlagenbild mit Darstellung des verarbeiteten Bedarfs.</li></ul>**5578:**<ul><li>Neue Anlagen 6.1 und 18.1.</li><li>Anlagen 9.1/9.2 mit Zubringerpumpe UP1.</li><li>Bis zu drei TROVIS-I/O-Erweiterungsmodule konfigurierbar.</li></ul>**5579:**<ul><li>Neue Anlage 6.1.</li><li>Anlagen 9.1/9.2 mit Zubringerpumpe UP1.</li></ul>**5578-E:**<ul><li>Entladeschutz für Trinkwasser- und Pufferspeicher.</li><li>Ausgang der Frischwassermodul-Pumpe von AA2 auf AA4 verlegt.</li><li>Anzeige des TWW-Betriebsstatus.</li></ul> |
| **2.60** | 2.51 | **5573-1:**<ul><li>Gleitende Nachtabsenkung je Heizkreis (`CO1/CO2 → F28`).</li><li>Funktionsblöcke `CO1/CO4 → F27` für Entladeschutz.</li><li>Speicher-Bodensensor RüF2 als Abschaltsensor der thermischen Desinfektion (`CO4 → F24`).</li><li>Freie Zuweisung des Analogausgangs AA1 (`CO5 → F34`).</li><li>AA1 im Gesamtanlagenbild und Handbetrieb verfügbar.</li></ul> |
| **2.61** | 2.51 / 2.60 | **5573, 5575, 5576, 5578, 5579, 5578-E:**<ul><li>Gleitende Nachtabsenkung separat je Heizkreis, je nach Modell über `F04` oder `F28`.</li><li>Separate Funktionsblöcke zur Aktivierung des Entladeschutzes.</li></ul>**5573, 5576, 5578, 5579, 5578-E:**<ul><li>Freie Analogausgangs-Zuweisung über CO5.</li></ul>**5578, 5578-E:**<ul><li>RüF2 als Abschaltsensor für die thermische Desinfektion.</li><li>Zusätzlicher Pufferspeicher-Bodensensor SF3 mit außentemperaturabhängiger Umschaltung.</li><li>Alternativer Sensor für die SLP-Drehzahlsteuerung.</li><li>Drehzahlgeregelte Zirkulationspumpe zur Regelung der Rücklauftemperatur über RüF4/AF2.</li><li>Gerätebusadressen 11–19 für TROVIS I/O.</li><li>Analogausgänge im Gesamtanlagenbild und Handbetrieb verfügbar (5578: AA1/AA2; 5578-E: AA1–AA4).</li></ul>**5573-1:**<ul><li>Interne Änderungen und Anpassung von Parameterbezeichnungen (gegenüber 2.60).</li></ul> |
| **2.62** | 2.61 | **5573-1, 5578-E:**<ul><li>Interne Änderungen.</li></ul> |
| **2.63** | 2.61 / 2.62 | **5573, 5573-1, 5576, 5578, 5578-E, 5579:**<ul><li>Neue Analogausgangs-Zuweisung „3-V-Versorgung“.</li></ul>**5578-E:**<ul><li>Korrektur des Gültigkeitsbereichs der internen Uhrzeit.</li></ul>**5575:**<ul><li>Interne Änderungen.</li></ul> |
| **2.64** | 2.63 | **5578-E:**<ul><li>Interne Änderungen.</li><li>Nicht kompatibel mit 5578-1113.</li></ul> |
| **2.66** | 2.64 | **5578-E:**<ul><li>Optimierung der Relais-Haltespannung.</li><li>Verbesserte Kommunikation mit SAM DISTRICT ENERGY.</li><li>Interne Änderungen.</li><li>Nicht kompatibel mit 5578-1113.</li></ul> |
| **2.68** | 2.66 | **5578-E:**<ul><li>Release-Version mit allen Vorabversionen 2.66A bis 2.66G.</li></ul> |
| **3.00.xx** | 2.63 / 2.68 | **5573, 5573-1:**<ul><li>Angleichung der Firmware-Versionierung.</li></ul>**5578-E:**<ul><li>Externe Bedarfsvorgabe über Modbus.</li><li>Konfigurierbarer Rücklaufgrenzwert bei Pufferspeicherladung für Anlagen 3.8, 3.9 und 5.9.</li><li>Neue Anlage 3.8 ohne Regelventil HK2.</li><li>Neue Anlage 20.0 mit drehzahlgeregelter Frischwasserpumpe und Ventil.</li><li>Interne Optimierungen.</li></ul> |
| **3.05.xx** | 3.00.xx | **5573:**<ul><li>Interne Optimierungen.</li></ul>**5573-1:**<ul><li>Integration eines Vortex-Durchflusssensors über AE1 mit externer Versorgung.</li><li>Taktbetrieb der Zirkulationspumpe.</li><li>Einstellbare Begrenzung externer Bedarfsanforderungen über 0–10 V oder Gerätebus.</li><li>Fühlerkorrektur für 0–10-V-Eingang (`CO5 → F20`).</li></ul>**5578-E:**<ul><li>Vortex-Durchflusssensoren über AE1–AE3.</li><li>Neue Analogausgangs-Zuweisung „5-V-Versorgung“.</li><li>Zapfdurchflussabhängige Verhältnisregelung für Frischwassermodule.</li><li>Taktbetrieb der Zirkulationspumpe.</li><li>Neue Anlage 3.7: Frischwassermodul-Regelkreis.</li><li>Neue Anlagen 27.1 und 27.8 mit nachgeschaltetem Speichersystem.</li><li>Fühlerkorrektur für 0–10-V-Eingangssignale (`CO5 → F20`).</li><li>Interne Optimierungen.</li></ul> |
| **3.06.xx** | 3.05.xx | **5573, 5573-1, 5578-E:**<ul><li>Fernstart der Estrichtrocknung über Modbus-Register.</li><li>Anzeige aller anstehenden und behobenen Störmeldungen im Alarm-Log.</li><li>Interne Optimierungen.</li></ul>**5573-11:**<ul><li>Explizit nicht kompatibel.</li></ul> |
| **3.07.xx** | 3.06.xx | **5578-E:**<ul><li>Umsetzung der Anforderungen der RED-DA-Richtlinie (2014/53/EU).</li><li>Firmware-Downgrade nicht mehr möglich.</li><li>Bei aktiver Bluetooth-Schnittstelle werden Netzwerkschnittstellen gesperrt und aktive Verbindungen getrennt.</li><li>Nicht kompatibel mit 5578-1113.</li></ul> |
| **3.08.xx** | 3.06.xx / 3.07.xx | **5573, 5573-1, 5578-E:**<ul><li>Neue Funktion Schnellaufheizen für HK1 und HK2.</li><li>Rampenfunktion beim Betriebsartenwechsel Tag/Nacht und Nacht/Tag.</li><li>Interne Optimierungen.</li></ul>**5578-E:**<ul><li>Schnellaufheizen zusätzlich für HK3 und mit TROVIS I/O für HK11, HK12 und HK13.</li></ul>**5573-11:**<ul><li>Explizit ausgeschlossen.</li></ul> |
| **3.09.xx** | 3.08.xx | **5573, 5573-1, 5578-E:**<ul><li>TWW-Vorrangschaltung durch Stand-by-Betrieb.</li><li>Externe Freigabe für den Trinkwasserkreis.</li></ul>**5573-11:**<ul><li>Explizit ausgeschlossen.</li></ul> |
| **3.10.xx** | 3.09.xx | **5573-1, 5578-E:**<ul><li>Einstellmöglichkeit für den tatsächlich zu erwartenden Zapfvolumenstrom bei Vortex-Durchflusssensoren.</li><li>SLP-Drehzahlregelung um Parameter „Maximaldrehzahl“ (in %) erweitert (`CO1/CO4 → F21`).</li><li>Interne Optimierungen.</li></ul>**5573-11:**<ul><li>Kompatibilität nicht eindeutig bestätigt.</li></ul> |
| **3.11.xx** | 3.10.xx | **5578-E:**<ul><li>Interne Optimierungen.</li></ul> |

## **4. Lessons learnt**

**1. Nicht jede Firmware für jedes Modell.** Firmwares besitzen modellübergreifend eine weitgehend gemeinsame Entwicklungsgeschichte. Gleiche Versionsnummern bedeuten jedoch nicht automatisch uneingeschränkte Kompatibilität mit allen Modellen.

**2. Firmwareversion und Gerätekompatibilität getrennt betrachten.** Eine gemeinsame Versionshistorie ist sinnvoll; die tatsächliche Kompatibilität muss aber über Modell und Untermodell ermittelt werden. Besonders 5573-11 und 5578-E benötigen separate Regeln.

**3. Gleiche Funktionen können unterschiedliche Konfigurationsadressen besitzen.** Beispielsweise verwendet die gleitende Nachtabsenkung bei den klassischen 5576/5579 den Funktionsblock `F04`, bei 5578 und 5578-E dagegen `F28`. Die Versionshistorie beschreibt also eine gemeinsame Funktion, nicht zwingend dieselbe Modbus- oder CO-/PA-Konfiguration.

**4. Firmwarestand und Funktionsverfügbarkeit unterscheiden.** Eine Funktion kann in der Firmware enthalten sein, aber wegen der Gerätehardware, Anlagenkennziffer oder fehlender Ein-/Ausgänge nicht nutzbar sein. Gerade beim 5575-002x ohne Gerätebus sowie beim 5578-E mit unterschiedlichen RS-485-Schnittstellen ist das relevant.

Für unsere Bibliothek `trovis-modbus` wäre deshalb eine zentrale Firmware-Feature-Historie mit zusätzlichen Modell- und Versionsbedingungen die sauberere Grundlage als sieben getrennte Änderungshistorien. Die vorstehende Tabelle bildet dafür eine gemeinsame Dokumentationsbasis; sie ist noch keine verifizierte Liste aller tatsächlich nutzbaren Features jeder Modell-/Firmware-Kombination.
