<img width="100%" alt="SAMSON TROVIS controllers" src="images/cover_pic.png" /><br/><br/>

# Samson Trovis 557x Heating Controllers<br><small>(and compatible models from Yados, Sauter, Pewo ...)</small>

> [!NOTE]
> <img height="12px" alt="english" src="images/english_15px.png" /> **Note as of 09/2026:**<br/>_After being online and growing for several years,<br>
> this Repo and its Wiki are currently undergoing a major revision.<br>
> You can expect broken links and moved files until the revision is finished._<br><br>
> <img height="18px" alt="english" src="images/german_15px.png" /> **Hinweis, Stand 09/2026:**<br/>_Nachdem dieses Wiki viele Jahre online war und gewachsen ist,<br>
> unterliegt es nun einer gründlichen Überarbeitung.<br>
> Mit kaputten Links / verschobenen Dateien ist bis zum Ende der Überarbeitung zu rechnen._

<br>

<a name="project-purpose"></a>

<table width="100%">

<tr width="100%">
<th width="50%"><img height="10px" alt="deutsch" src="images/german_15px.png" /> DE &nbsp; Wozu dieses Projekt?</th>
<th width="50%"><img height="10px" alt="english" src="images/english_15px.png" /> EN &nbsp; What is this project about?</th>
</tr>

<tr>
<td width="50%" valign="top">
Diese Reise begann 2014 auf der Suche nach tiefergehenden Informationen über meinen Pewo PCR06 Heizungsregler. Mein Ziel war das Lesen und Visualisieren der eingestellten Parameter sowie der Betriebsdaten in meinem damaligen Python-basierten SmartHomeNG Home Automation System.

<br>Es stellte sich heraus, dass der PCR06 identisch zur Samson TROVIS 5575 ist - dass es sich um eine ganze Produktfamilie handelt, und dass die Regler als OEM auch noch unter anderen Namen auf dem Markt sind (Pewo, Yados, Sauter).

Heute wird die Software für meine mittlerweile getauschte 5576-0003 entwickelt und auf meiner „Bastelstrecke“ (5578 + 5579) sowohl mit Modbus/TCP als auch Modbus/RTU getestet. Sie ist auf allen Modellen mit Modbus-Schnittstelle lauffähig (5571, 5573(-1),5575, 5576, 5578(-E)).

<blockquote>
<strong>Hinweis:</strong> Soll eine 5575 / ein Pewo PCR-06 angebunden werden, bitte
<a href="https://github.com/Tom-Bom-badil/samson_trovis_557x/discussions/6#discussioncomment-5204224">diesen Hinweis</a>
beachten. Danke an @edomi-fan, der nach mehreren Jahren das Geheimnis dieses Modells endlich lüften konnte!</blockquote>

Dieses Wiki soll weiterhin der Zusammenfassung von allen möglichen Informationen zu den verschiedenen Modellen sowie ihrer Anbindung dienen und gleichzeitig den Einstieg in das Thema „Modbus“ erleichtern (siehe Kapitel im Anhang).

Das Wiki wurde über viele Jahre (bis ca. Mitte 2026) ausschließlich auf Deutsch geführt. Da im Rahmen von Umstellungen im Home Assistant Core (`modbus-connection`) Trovis aber als erstes Referenz- und Beispielprojekt verwendet wurde, kamen einige internationale Teilnehmer hinzu. Entsprechend wird es jetzt zumindest teilweise zweisprachig geführt.

<a href="images/shng-screensot-2017.png" target="_blank">
  <img width="100%" alt="Screenshot 1" src="images/shng-screensot-2017.png" />
</a>
<p align="center"><sup>SmartHomeNG / SmartVISU, 2017</sup></p>

</td>

<td width="50%" valign="top">
This journey began in 2014 when I was looking for more detailed information about my Pewo PCR06 heating controller. My goal was to read and visualize its configuration parameters and operating data in my Python-based SmartHomeNG home automation system I was using at the time.

<br/>It turned out that the Pewo PCR06 is identical to the Samson TROVIS 5575, that it belongs to an entire family of heating controllers, and that these controllers are also sold as OEM products under other brand names (Pewo, Yados, Sauter).

Today I develop the software for my TROVIS 5576-0003, which has replaced the original controller, and is tested on my dev setup (5578 + 5579) using both Modbus/TCP and Modbus/RTU. It runs on all models equipped with a Modbus interface (5571, 5573(-1),5575, 5576, 5578(-E)).

<blockquote>
<strong>Note:</strong> If you want to connect a 5575 / Pewo PCR-06, please read <a href="https://github.com/Tom-Bom-badil/samson_trovis_557x/discussions/6#discussioncomment-5204224">this note</a>. Many thanks to @edomi-fan, who finally managed to uncover the secret of this model after several years of tinkering!
</blockquote>

This wiki is intended to also serve as a collection of information about the various controller models and how to connect them, while also providing an introduction to Modbus for readers who are new to the subject (see the chapters in the appendix).

For many years (until around mid-2026), this wiki was maintained exclusively in German. However, when TROVIS was used as the first reference and example project for changes in Home Assistant Core (`modbus-connection`), several international contributors joined the project. As a result, the wiki is now maintained at least partly in both German and English.

<a href="images/ha-yaml-screenshot-2025-3.png" target="_blank">
  <img width="100%" alt="Screenshot 2" src="images/ha-yaml-screenshot-2025-3.png" />
</a>
<p align="center"><sup>HomeAssistant (YAML-config), 2025</sup></p>

</td>

</tr>
</table>

<br/><br/>

<a name="how-does-it-work"></a>

<table width="100%">

<tr>
<th width="50%">
<img height="10px" alt="deutsch" src="images/german_15px.png" /> DE &nbsp; Wie funktioniert das?
</th>

<th width="50%">
<img height="10px" alt="english" src="images/english_15px.png" /> EN &nbsp; How does it work?
</th>
</tr>

<tr>

<td width="50%" valign="top">

Grundsätzlich verfügen die Regler -je nach Modell- über verschiedene Schnittstellen:

<ul>
<li>einen <strong>Gerätebus</strong> (vermutlich RS485 mit HART®-Protokoll) zur Kommunikation mit einem Leitsystem,</li>

<li>einen <strong>Zählerbus (M-Bus)</strong> für einen oder mehrere Wärmemengenzähler,</li>

<li>einen <strong>Systembus</strong> (RS232 mit dem Protokoll Modbus RTU; teilweise auch per SPI an der Frontbuchse verfügbar), z. B. zur Kommunikation mit TROVIS-VIEW.</li>
</ul>

In diesem Projekt wird der Systembus verwendet, um über Modbus sogenannte <strong>Register</strong> (16-Bit-Speicherplätze, engl. Parameters → PA1..n) und <strong>Schalter</strong> (Einzelbits, engl. Coils → CO1..n) mit den vorhandenen Einstellungen und Betriebswerten in regelmäßigen Intervallen auszulesen.


Das Projekt besteht demzufolge aus zwei Teilen:

<ul>
<li>Der <strong>hardwareseitigen Anbindung</strong> mit einem speziell gefertigten seriellen Kabel und dem richtigen Setup der Verbindung PC ↔ Regler (USB, LAN, WLAN – je nach verwendetem Adapter).</li>

<li>Der <strong>softwareseitigen Anbindung</strong> an verschiedene Heimautomationssysteme. Hierfür wurde auch eine neutrale Bibliothek geschaffen, welche die Bedienung der TROVIS in Standard-Python-Funktionen übersetzt und von den einzelnen Systemen verwendet werden kann, ohne das berühmte Rad jedes Mal neu erfinden zu müssen.</li>
</ul>

<p align="center">
    <a href="images/cable_tinkering.png" target="_blank">
    <img width="90%" alt="Screenshot 2" src="images/cable_tinkering.png" />
    </a>
    <sup>Making a new connection cable</sup>
</p>

</td>

<td width="50%" valign="top">

Depending on the model, the controllers provide several different interfaces:

<ul>
<li>a <strong>device bus</strong> (likely RS485 using the HART® protocol) for communication with a higher-level control system,</li>

<li>a <strong>meter bus (M-Bus)</strong> for one or more heat meters,</li>

<li>a <strong>system bus</strong> (RS232 using the Modbus RTU protocol; on some models also available via SPI at the front connector), for example for communication with TROVIS-VIEW.</li>
</ul>

In this project, the system bus is used to periodically read the controller's current settings and operating values via Modbus. These are stored in so-called <strong>registers</strong> (16-bit memory locations, referred to as Parameters → PA1..n) and <strong>coils</strong> (individual bits → CO1..n).

Accordingly, the project consists of two main parts:

<ul>
<li>The <strong>hardware connection</strong>, using a specially made serial cable and the appropriate setup for the connection between the PC and the controller (USB, LAN or Wi-Fi, depending on the adapter being used).</li>

<li>The <strong>software integration</strong> with various home automation systems. For this purpose, a system-independent library was also created that translates interaction with the TROVIS controller into standard Python functions. This library can then be used by the individual systems without having to reinvent the wheel each time.</li>
</ul>

<p align="center">
    <a href="images/ready_to_go.png" target="_blank">
    <img width="90%" alt="Screenshot 2" src="images/ready_to_go.png" />
    </a><br/>
    <sup>Ready to start!</sup>
</p>

</td>

</tr>
</table>

<br/><br/>

<a name="requirements-and-costs"></a>
<table width="100%">

<tr>
<th width="50%">
<img height="10px" alt="deutsch" src="images/german_15px.png" /> DE &nbsp; Was wird benötigt, und was kostet das?
</th>

<th width="50%">
<img height="10px" alt="english" src="images/english_15px.png" /> EN &nbsp; What's required, and how much is it?
</th>
</tr>
<tr>

<td width="50%" valign="top">

Um eine Kommunikation mit dem Regler aufzubauen, wird Folgendes benötigt:

<ul>

<li>
Ein <strong>USB-, LAN- oder Wi-Fi-Adapter</strong> (ich selbst verwende den
<a href="https://www.usriot.com/products/serial-ttl-to-ethernet-module.html">USR-TCP232-T2</a>,
da ich von dieser Firma bereits einen RS485-Adapter an meiner Helios KWL im Einsatz habe).
Weiterhin habe ich auch erfolgreich einen
<a href="https://www.amazon.de/gp/product/B01N9RZK6I">USB-FTDI-Adapter</a>
ausprobiert, wie er auch für das Flashen von ESP-Modulen verwendet wird.<br/><br/>

<blockquote>
<strong>🔥 Update:</strong> Mittlerweile verwende ich den USR-K7, der den 232-T2 nach mehreren Jahren Betrieb abgelöst hat (siehe Ende der Bauanleitung). Dadurch wird keine virtuelle Software-Schnittstelle mehr benötigt.<br/>Auch ist die Anbindung von ESPs über die Jahre einfacher geworden; hierfür gibt es in den Diskussionen einige Beispiele.
</blockquote>

</li>
</ul>


<ul>
<li>
Ein <strong>altes LAN- oder RJ45-Telefonkabel mit 8 Pins</strong> für die seitliche Buchse am Gerät (= serielles Kabel Marke „Eigenbau“).
Wer sauber und schick arbeiten möchte, besorgt sich noch eine passende
<a href="https://www.reichelt.de/Buchsenleisten/2/index.html?ACTION=2&LA=2&GROUPID=7435"><strong>Buchsenleiste</strong></a>
(weiblich/female) für den Anschluss des Kabels an den Adapter sowie etwas <strong>Schrumpfschlauch</strong> für die Isolierung der einzelnen Pins nach dem Löten.
</li>

<li>
<s>Eine <strong>virtuelle Software-Schnittstelle</strong>, über die der Computer (z. B. Raspi, NAS oder PC) mit dem Regler kommuniziert. Diese kann entweder mit Bordmitteln oder als kostenloser Download realisiert werden.</s><br/><br/>

<blockquote>
<strong>🔥 Update:</strong>
Bei den Anbindungen mit den neuen Adaptern (mit 🔥 rechts gekennzeichnet) ist keine virtuelle Schnittstelle mehr notwendig, da sie per Modbus/TCP arbeiten. Virtuelle Schnittstellen werden somit nur noch bei „klassischen“ Anbindungen per serieller Direktverbindung oder USB benötigt.
<blockquote>
</li>

</ul>

<ul>
<li>
Als Werkzeug wird ein <strong>Lötkolben mit dem üblichen Lötzubehör</strong> benötigt (zum Anlöten des Kabels an die Buchsenleiste oder direkt an den TTL-Adapter).<br/><br/>

<blockquote>
<strong>🔥 Update:</strong>
Mittlerweile gibt es auch RJ45-Kabel mit Schraubterminals günstig zu kaufen; somit sind nun auch lötfreie Verbindungen möglich.
<blockquote>
</li>
</ul>

Wenn man irgendwo also noch ein altes Netzwerk- oder Telefonkabel herumliegen hat, liegen die Kosten mit einem günstigen USB-Adapter unter 10 Euro; mit einem LAN-Adapter etwas höher bei ca. 20–40 Euro (je nach verwendetem Adapter).

<p align="center">
    <a href="images/various_adapters2.png" target="_blank">
    <img width="90%" alt="Screenshot 2" src="images/various_adapters2.png" />
    </a><br/>
    <sup>ser2net Adapters</sup>
</p>

</td>


<td width="50%" valign="top">

To establish communication with the controller, the following components are required:

<ul>

<li>
A <strong>USB, LAN or Wi-Fi adapter</strong> (I personally use the
<a href="https://www.usriot.com/products/serial-ttl-to-ethernet-module.html">USR-TCP232-T2</a>,
as I already had good experience with an RS485 adapter from the same manufacturer on my Helios ventilation system).
I have also successfully tested a
<a href="https://www.amazon.de/gp/product/B01N9RZK6I">standard USB FTDI adapter</a>, of the type commonly used for flashing ESP modules.<br/><br/>

<blockquote>
<strong>🔥 Update:</strong> Meanwhile I am using the USR-K7, which replaced the 232-T2 after several years of operation (see the end of the assembly instructions). With this adapter, a virtual software interface is no longer required.<br/>In addition, connecting ESP devices has also become easier over the years; several examples can be found in the discussions.
</blockquote>

</li>
</ul>

<ul>
<li>
An <strong>old LAN cable or 8-pin RJ45 telephone cable</strong> to connect the adapter to the socket on the side of the controller (= a homemade serial cable).
For a cleaner and more professional setup, you may also want to use a suitable
<a href="https://www.reichelt.de/Buchsenleisten/2/index.html?ACTION=2&LA=2&GROUPID=7435"><strong>female pin header</strong></a>
for connecting the cable to the adapter, as well as some <strong>heat-shrink tubing</strong> to insulate the individual pins after soldering.
</li>

<li>
<s>A <strong>virtual serial interface</strong> through which the computer (e.g. Raspberry Pi, NAS or PC) communicates with the controller. This can either be provided using built-in operating-system functionality or free software.</s><br/><br/>

<blockquote>
<strong>🔥 Update:</strong> 
For connections using the newer adapters (marked with a 🔥 in the menu on the right), a virtual interface is no longer required because these adapters are accessed directly via Modbus/TCP. It is therefore only still needed for “classic” setups using a direct serial connection, USB or Modbus RTU adapters.
</blockquote>
</li>
</ul>

<ul>
<li>
A <strong>soldering iron and the usual soldering equipment</strong> are required as tools (to solder the cable to the female pin header or directly to the TTL adapter).<br/><br/>

<blockquote>
<strong>🔥 Update:</strong>
Meanwhile, inexpensive RJ45 cables with screw terminals have also become available, enabling solderless connections.
<blockquote>
</li>
</ul>

</li>
</ul>

So, if you already have an old network or telephone cable lying around, the total cost can be less than €10 when using an inexpensive USB adapter. With a LAN adapter, the cost is somewhat higher at around €20–40, depending on the adapter used.

<p align="center">
    <a href="images/solder-free-connections.png" target="_blank">
    <img width="90%" alt="Screenshot 2" src="images/solder-free-connections.png" />
    </a><br/>
    <sup>Also possible: Solder-free installation.</sup>
</p>

</td>

</tr>
</table>