_<todo - smartVISU Widget muss noch erstellt werden>_

Derzeit werden die Elemente noch einzeln und nicht als kombiniertes Widget in den HTML-Code eingefügt. In der Beispielseite hier wird z.B. folgendes angezeigt:

Links:
* Umschaltbare svg's mit Hydraulikschema und farbiger Kennzeichnung des aktuellen Betriebszustands (Aus, Heizung, Warmwasser); darauf die aktuellen Messwerte aus dem Regler; klick=vergrößerte Ansicht mit zusätzlichen Beschriftungen.
* In 'Plain HTML/CSS' gezeichneter Regler mit svg's für die Bedienknöpfe; im Display als HTML-Tabelle die Betriebsdaten; Klick=Plot mit Wochenansicht der gemessenen Temperaturen.
* Unter dem Display ist auf der freien Fläche noch ein Plot mit der aktuell eingestellten Heizkurve inkl. möglicher Begrenzungswerte geplant (VLmin, VLmax).

Rechts:
* Verschiedene Plots mit historischen Betriebswerten (Standardansicht=jeweils 2 Tage, Klick=Popup mit 7-Tages-Ansicht). Alle histirischen Daten kommen aus einer MariaDB (MySQL) Datenbank, die von shNG beschrieben wird.

![Beispiel1](https://user-images.githubusercontent.com/20954551/71661699-5336fb80-2d4f-11ea-9153-201dc349fa5d.png)

![Beispiel2](https://user-images.githubusercontent.com/20954551/71663900-3d2d3900-2d57-11ea-8353-309e2d9fb924.png)

![Beispiel3](https://user-images.githubusercontent.com/20954551/71661880-e40dd700-2d4f-11ea-8eaf-649efa3ac873.png)
