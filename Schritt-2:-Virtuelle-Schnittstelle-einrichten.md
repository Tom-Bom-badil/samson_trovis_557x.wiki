# Für USB-Adapter

In aktuellen Betriebssystemen wird ein USB-Adapter nach dem Einstecken normalerweise automatisch erkannt:

**Windows (ca. ab Win7):** Eine Schnittstelle 'COMx' (x=nächster freier COM-Port) wird automatisch eingerichtet. Welcher Port für 'x' verwendet wird, lässt sich über den Gerätemanager ermitteln. Bitte den Port notieren, da wir diesen im nächsten Schritt zum Testen von Kabel und Adapter per Trovis-View benötigen.

_Bitte beachten: Nach Angaben einiger Nutzer sollte kein zu hoher COM-Port für die Schnittstelle gewählt werden; ggf. nicht mehr benötigte niedrige COM-Ports im Gerätemanager löschen und das USB-Kabel Adapter abziehen und neu einstecken. Bei einem User funktionierte z.B. COM14 nicht; nach Umstellung auf COM3 lief dann alles problemlos._

**Unix / Linux:** Der USB-Adapter ist zumeist unter /dev/ttyUSBx oder /dev/ttyAMAx ansprechbar. x steht wie der COM-Port unter Windows für eine Zahl (hier meist 0).

_Bitte beachten: Aus meinem Helios-Projekt weiss ich, dass Devices unter /dev/tty* oft für Standard-Benutzer nicht ansprechbar sind. Grund sind fast immer fehlende Rechte. Ein einmaliges `sudo chmod 777 /dev/ttyUSB0` (oder ttyAMA1, oder welcher Port auch immer zugewiesen ist) wirkt hier oft Wunder. (Für die Sicherheitsfetischisten: Sinn oder Unsinn von 777 möchte ich hier nicht diskutieren. Wem das nicht gefällt, der darf für seinen Adapter gern eigene Methoden austüfteln, um ihn zum Laufen zu bringen.)_

# Für LAN-/Wifi-Adapter

LAN-/Wifi-Adapter sind am Anfang etwas aufwendiger zu konfigurieren, da diesen meist erst eine passende IP-Adresse zugewiesen werden muss. PC bzw. Raspi müssen sich im selben Netzwerk wie der Adapter befinden (z.B. 192.168.178.xx bei einer Fritzbox als Router mit Standardeinstellungen). Wichtig: Man sollte unbedint eine feste IP im Adapter einstellen, um spätere Probleme durch wechselnde IP's (DHCP) zu vermeiden.

_*Tip:* Konfiguriere das Wifi Deines Smartphones kurzzeitig auf 'fixed IP' mit einer Adresse im Auslieferungs-Adreßbereich des Adapters - dann kann man von dort aus im Browser meist die Config-Seite des Adapters erreichen._

**Windows:** Für Windows liefern einige Adapterhersteller bereits Software mit, um eine virtuelle Schnittstellen zu erstellen (z.B. die Windows-Software [VCOM](https://www.usriot.com/e/search/result/?searchid=162#!Downloads) von USRIOT). Vereinfacht gesagt wird bei dieser Art von Software ein Treiber bzw. Geräteport installiert, der dann auf einen COM-Port gemapped wird. Das weitere Prozedere ist  dann identisch zu USB-Apaptern.

**Unix / Linux:** Hier kann man sich mit Bordmitteln eine virtuelle Schittstelle schnell selbst erstellen:










Nach der Installation der VCOM-Software muß der verwendete Adapter


: Adapter mittels Kabeln mit Regler sowie LAN/USB verbinden, Virtuellen Port COMx erstellen, Trovis View auf COMx einstellen, Regler auslesen --> wenn kein Fehler kommt, ist alles ok).