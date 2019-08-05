# USB-Adapter

Für USB-Adapter sind keine gesonderten Einstellungen notwendig; diese sollten 'out-of-the-box' funktionieren.

# LAN/WiFi-Adapter

Damit der Adapter im Netzwerk ansprechbar ist, muss sich seine IP-Adresse im gleichen Bereich wie alle anderen Geräte befinden. Leider scheinen die meisten Hersteller ihre Adapter auf etwas 'exotische' feste IP-Adressen einzustellen, und die Option 'DHCP' scheint meist deaktiviert zu sein.

Dies bedeutet, dass man sich einmalig mit dem Adapter verbinden muss, um ihn in den richtigen Adreßbereich zu schieben bzw. DHCP zu aktivieren. Ich empfehle grundsätzlich die Vergabe einer passenden festen IP, da der Einsatz von DHCP mit wechselnden IP-Adressen jedes Mal auch eine Anpassung der Schnittstelle mit sich bringt (siehe nächster Schritt).

Eine typische Beispielkonfiguration mit einer Frizbox als Router könnte also lauten:

- Router (Fritz): IP 192.168.178.1
- Raspi mit smartHomeNG: IP 192.168.178.2, Subnet 255.255.255.0, Gateway 192.168.178.1
- LAN/Wifi-Adapter für die Trovis: IP 192.168.178.3, Subnet 255.255.255.0, Gateway 192.168.178.1

_Tip: Konfiguriere das WiFi Deines Smartphones kurzzeitig auf 'fixed IP' mit einer Adresse im Auslieferungs-Adreßbereich des LAN/WiFi-Adapters. Anschließend kann man von dort aus im Browser meist die Config-Seite des Adapters erreichen, indem man die werksseitig eingestellte IP des Adapters in die Adressleiste eintippt. Nun die IP-Adresse in den bereich des heimischen netzwerkes ändern, speichern und den Adapter neu starten - schon ist dieser im Netzwerk zu sehen._
