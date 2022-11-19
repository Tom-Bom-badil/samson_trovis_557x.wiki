# USB-Adapter

Für USB-Adapter sind keine gesonderten Einstellungen notwendig; diese sollten 'out-of-the-box' funktionieren.

# LAN/WiFi-Adapter

> Hinweis: Eine Liste der bereits getesteten Adapter findet sich [hier](https://github.com/Tom-Bom-badil/samson_trovis_557x/wiki/Funktionierende-Adapter). Die Screenshots verstehen sich als Beispiel von einem Adapter der Forma USRIOT (USR TCP-232-T2) - auf Adaptern anderer Hersteller können die Konfigurationsseiten natürlich anders aussehen, das Grundprinzip bleibt aber gleich.

Damit der Adapter im Netzwerk ansprechbar ist, muss sich seine IP-Adresse im gleichen Bereich wie alle anderen Geräte befinden. Leider scheinen die meisten Hersteller ihre Adapter auf etwas 'exotische' feste IP-Adressen einzustellen, und die Option 'DHCP' scheint meist deaktiviert zu sein.

Dies bedeutet, dass man sich einmalig mit dem Adapter verbinden muss, um ihn in den richtigen Adreßbereich zu schieben bzw. DHCP zu aktivieren. Ich empfehle grundsätzlich die Vergabe einer passenden festen IP, da der Einsatz von DHCP mit wechselnden IP-Adressen jedes Mal auch eine Anpassung der Schnittstelle mit sich bringt (siehe nächster Schritt).

Eine typische Beispielkonfiguration mit einer Fritzbox als Router könnte also lauten:

- Router (Fritz): IP 192.168.178.1
- Raspi mit smartHomeNG: IP 192.168.178.2, Subnet 255.255.255.0, Gateway 192.168.178.1
- LAN/Wifi-Adapter für die Trovis: IP 192.168.178.8, Subnet 255.255.255.0, Gateway 192.168.178.1

> Tip: Werksseitig sind LAN/WiFi-Adapter oft mit nicht direkt erreichbaren IP's ausgestattet. Konfiguriere daher das WiFi Deines Smartphones kurzzeitig auf 'fixed IP' bzw. 'manual' im Adreßbereich des LAN/WiFi-Adapters.<br/><br/>_Beispiel: Adapter hat werksseitig die 192.168.0.7 (z.B. USR-K7)_<br/>_Smartphone: IP-Adresse 192.168.0.3, Teil-/Subnet 255.255.255.0, Router/DNS/Gateway 192.168.178.1 (FritzBox)._<br/><br/>Anschließend lässt sich im Browser die Config-Seite des Adapters über '192.168.0.7' erreichen. Dort nun die IP-Einstellungen in den Bereich des heimischen Netzwerks ändern (z.B. IP 192.168.178.x, Subnet 255.255.255.0, DNS+Gateway 192.168.178.1), speichern und den Adapter neu starten - schon ist dieser im lokalen Netzwerk erreichbar. Am Ende das Smartphone wieder auf 'Auto-IP' bzw 'DHCP' stellen, fertig.

Im Folgenden nun einige Screenshots, wie die Einrichtung bei USR / Waveshare-Adaptern erfolgt:

1. Übersichtsseite<br/>
![1_uebersicht](https://user-images.githubusercontent.com/20954551/62520362-b7e83b80-b82d-11e9-9e99-c637ca0f23aa.png)

2. Netzwerkeinstellungen<br/>
![2_netzwerk](https://user-images.githubusercontent.com/20954551/62520390-ca627500-b82d-11e9-8905-ecff3e9ecc23.png)

3. Serielle Schnittstelle<br/>
![3_schnittstelle](https://user-images.githubusercontent.com/20954551/62520422-da7a5480-b82d-11e9-92e7-ce2cb2c6b72e.png)

4. Diverse Einstellungen (1)<br/>
![4_diverses](https://user-images.githubusercontent.com/20954551/62520442-e403bc80-b82d-11e9-9130-23352a62f44c.png)

5. Diverse Einstellungen (2)<br/>
![5_diverses2](https://user-images.githubusercontent.com/20954551/62520478-f847b980-b82d-11e9-9ab1-6db7294ed44a.png)

6. Neustart durchführen (Achtung - Modul bootet dann mit der neuen IP-Adresse!)<br/>
![6_restart](https://user-images.githubusercontent.com/20954551/62520517-11506a80-b82e-11e9-9e1d-99b48500cb79.png)
