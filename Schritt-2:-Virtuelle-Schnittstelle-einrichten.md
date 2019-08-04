# Für USB-Adapter

In aktuellen Betriebssystemen wird ein USB-Adapter nach dem Einstecken normalerweise automatisch erkannt:

**Windows (ca. ab Win7):** Eine Schnittstelle 'COMx' (x=nächster freier COM-Port) wird automatisch eingerichtet. Welcher Port für 'x' verwendet wird, lässt sich über den Gerätemanager ermitteln. Bitte den Port notieren, da wir diesen im nächsten Schritt zum Testen von Kabel und Adapter per Trovis-View benötigen.

_Bitte beachten: Nach Angaben einiger Nutzer sollte kein zu hoher COM-Port für die Schnittstelle gewählt werden; ggf. nicht mehr benötigte niedrige COM-Ports im Gerätemanager löschen und das USB-Kabel Adapter abziehen und neu einstecken. Bei einem User funktionierte z.B. COM14 nicht; nach Umstellung auf COM3 lief dann alles problemlos._

**Unix / Linux:** Der USB-Adapter ist zumeist unter /dev/ttyUSBx oder /dev/ttyAMAx ansprechbar. x steht wie der COM-Port unter Windows für eine Zahl (hier meist 0).

_Bitte beachten: Aus meinem Helios-Projekt weiss ich, dass Devices unter /dev/tty* oft für Standard-Benutzer nicht ansprechbar sind. Grund sind fast immer fehlende Rechte. Ein einmaliges `sudo chmod 777 /dev/ttyUSB0` (oder ttyAMA1, oder welcher Port auch immer zugewiesen ist) wirkt hier oft Wunder. (Für die Sicherheitsfetischisten: Sinn oder Unsinn von 777 möchte ich hier nicht diskutieren. Wem das nicht gefällt, der darf für seinen Adapter gern eigene Methoden austüfteln, um ihn zum Laufen zu bringen.)_

# Für LAN-/Wifi-Adapter

LAN-/Wifi-Adapter sind am Anfang etwas aufwendiger zu konfigurieren, da diesen meist erst eine passende IP-Adresse zugewiesen werden muss. PC bzw. Raspi müssen sich im selben Netzwerk wie der Adapter befinden (z.B. 192.168.178.xx bei einer Fritzbox als Router mit Standardeinstellungen). Wichtig: Man sollte unbedint eine feste IP im Adapter einstellen, um spätere Probleme durch wechselnde IP's (DHCP) zu vermeiden.

_*Tip:* Konfiguriere das Wifi Deines Smartphones kurzzeitig auf 'fixed IP' mit einer Adresse im Auslieferungs-Adreßbereich des Adapters - dann kann man von dort aus im Browser meist die Config-Seite des Adapters erreichen._

**Windows:** Für Windows liefern einige Adapterhersteller bereits Software mit, um eine virtuelle Schnittstellen zu erstellen (z.B. die Windows-Software [VCOM](https://www.usriot.com/e/search/result/?searchid=162#!Downloads) von USRIOT). Vereinfacht gesagt wird bei dieser Art von Software ein Treiber bzw. Geräteport installiert, der dann auf einen COM-Port gemapped wird. Das weitere Prozedere ist  dann identisch zu USB-Apaptern.  Auch hier bitte den Port notieren, da wir diesen im nächsten Schritt zum Testen von Kabel und Adapter per Trovis-View benötigen.

**Unix / Linux:** Hier kann man sich mit Bordmitteln eine virtuelle Schittstelle schnell selbst erstellen:

Unter /lib/systemd/system eine Datei `trovis.service`mit folgendem Inhalt erstellen (Achtung, root-Berechtigung erforderlich):


> [Install]  
> WantedBy=default.target  
>   
> [Unit]  
> Description=Samson Trovis RS232C controller for smarthomeNG  
> After=network.target  
> Before=smarthome.service  
>   
> [Service]  
> PIDFile=/usr/local/smarthome/var/run/trovis.pid  
> ExecStart=/usr/bin/socat -s -ly pty,link=/dev/ttytrovis,setuid=root,raw tcp:192.168.178.8:8234  
> User=root  
> Restart=always  
> RestartSec=10  
> Type=simple  

Bitte beachten: Am Ende der Zeile `ExecStart` die richtige IP und den Port von Deinem Adapter einstellen.

Mit `sudo service trovis enable` kann der Dienst bzw. die Schnittstelle jetzt dauerhaft aktiviert werden.

Weitere Befehle zur Steuerung der Schnittstelle: `sudo service trovis [start | stop | restart]`. Insbesondere ein `restart` kann manchmal bei einigen Adaptern erforderlich sein. Es scheint so, als würden manche LAN-Adapter nach einem gewissen Zeitraum ohne Aktivität (>z.B. 30 Minuten) die offene Verbindung kappen und in eine Art 'sleep mode' gehen; dann hilft ein einfaches `sudo service trovis restart`, und die Verbindung ist wieder da.
