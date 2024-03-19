# Erster Fully Functional Prototyp läuft
16.03.2024

Der erste Prototyp mit den finalen Widerstandswerten und dem finalen Code läuft seit heute. Mit einem 43k Widerstand wird ein Intervall von 5 Minuten und 3 Sekunden erreicht. Für den Spannungsteiler wird jetzt ein 39k Widerstand eingesetzt. Der gemessene ADC Wert wird in Grafana durch 214 dividiert. Die Genauigkeit ist ausreichend.

# Die ersten Prototypen laufen auf Langzeittest seit 3 Wochen
13.03.2024

Die ersten Prototypen in der HW Version 2.3 laufen seit 3 Wochen. Durch einige Optimierungen habe ich es geschafft, dass der gesamte Prozess "Aufwachen - Daten Senden - Schlafen legen" in 2,5 Sekunden geschafft ist. Das setzt allerdings voraus, dass das WLAN, in welches sich verbunden werden soll, auf einem festen Kanal gestellt ist. Ansonsten dauert das aushandeln zu lange (dann sind es ungefähr 5 Sekunden).
Die Laufzeit der Sensoren hängt stark von dem Intervall ab, dem die Daten gesendet werden. Momentan laufen hier 3 Sensoren: 210 mit 50 Sekunden Intervall, 209 mit einem Intervall von 2 Minuten 35 Sekunden und 208 mit einem Intervall von 6 Minuten 14 Sekunden. (Das hing grad mal davon ab, welche Widerstände ich zu dem Zeitpunkt zur Verfügung hatte.) Ein Intervall von 5 Minuten erfordert einen Widerstand von 42,887K - also nehmen wir hier 43K Widerstände in der finalen Version.
Es ist zwar noch etwas früh für eine genaue Diagnose, aber die vorläufige Projektion sagt folgende Laufzeiten voraus:
- 210: 88 Tage
- 209: 489 Tage
- 208: 239 Tage

Das 209 jetzt eine so gute Projektion hat, kann am Software-Stand liegen, eventuell auch an dem verwendeten Akku. Die Akkus sind alt und ich habe sie nicht nach ihrer Kapazität gemessen.
Auch ist in dieser Projektion eine Ladeschlussspannung von 2,7V angenommen worden. Es sieht so aus, als ob wir die Ladeschlussspannung eher bei 3,0V liegt, zumindest hat da der Lader den Ladevorgang angehalten. Die Ladekurve zeigt dort auch einen deutlichen Knick.

![Discharge_INR18650-30Q.png](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/Discharge_INR18650-30Q.png)

# Neue 18650 Akkus sind angekommen

09.03.2024

LiIon Akkus zu bestellen ist wirklich schwierig. Zum Einen sollen sie natürlich sicher sein, zum Anderen sollen sie auch nicht die Welt kosten. Ich hatte zuerst bei Ali welche bestellt (10 Stück). Die Bestellung wurde nach einer Woche ohne Kommentar storniert. Ich habe jetzt noch 3 weitere Bestellungen gemacht, jeweils 10 Stück, wovon eine jetzt angekommen ist.
Es sind INR18650-30Q, mit einer nominalen Kapazität von 3000mAh. Der Charger hat beim Entladen zwischen 2869mAh und 2900mAh gemessen. Das ist soweit durchaus erst einmal in Ordnung.
Die 18650 mit der höchsten Kapazität scheinen die 18650-30E zu sein, mit einer angegebenen Kapazität von 3500mAh. Diese hatte ich ursprünglich vor vielen Jahren schon einmal bestellt. Derzeit habe ich aber keinen Lieferanten gefunden, der sie vorrätig hat.

![INR18650](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/INR18650-30Q.jpeg)


# Der Lader ist angekommen

06.03.2024

Nach langer Überlegung habe ich mir einen SKYRC MC3000 zugelegt. Der kostet ca. 120€ hat aber alles, was wir für dieses Projekt brauchen. Er kann zwar über PC (Windows) gesteuert werden, jedoch ist die Windows App absolut unterirdisch.
Die Bluetooth App auf dem Handy ist dagegen genial! Man kann Programme anlegen, was der Charger wie machen soll - wirklich sehr praktisch.

![SKYRC MC3000 Charger](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/SKYRC_MC3000.jpeg)

# Leiterplatte Version 2.4 (noch nicht bestellt)

* Hier kommt noch eine Sicherung dazu (oder ein 0 Ohm Widerstand) um die Schaltung abzusichern. Aus eigener Erfahrung. ;)
* Auch kommt hier noch eine Ladebuchse für den Akku hinzu. In 2.3 war schon ein Connector dafür vorhanden, allerdings wurde nicht beachtet, dass die gängigen Ladebuchsen (5,5mm) die negative Spannung trennen und nicht die positive. Dies wurde hier behoben.

# Leiterplatte Version 2.3

![LTL Rev 2.3](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/LTL%20Revision%202.3.jpeg)

Viele Versionen später - das Wiki habe ich wohl nicht richtig gepflegt.
Es gab eine Major Version Upgrade (von 1 zu 2). Der Grund ist die grundlegende Änderung der Schaltung. Sie enthält jetzt einen Timer Chip und einen LDO, die die gesamte Schaltung stromlos schalten. Während dieser Schlafenszeit verbraucht die gesamte Schaltung weniger als 100nA. Alle 5 Minuten wird die Schaltung aufgeweckt, misst die Temperatur und Batteriespannung und dann legt der ESP die Schaltung am Timerchip wieder schlafen.

* Diese Version hat alle GPIOs des ESP8266 auf einem separaten Connector rausgeführt. So kann man zur Not dieses Board als Experimentierboard nutzen, ähnlich wie ein normales NodeMCU
* Es sind zwei Taster angebracht, Reset und Flash zum Firmware flashen. Um den ESP in den Flash Modus zu bringen, zuerst Reset drücken (und halten), dann Flash drücken (und halten), dann Reset loslassen und dann erst Flash loslassen. Manchmal muss man es öfter probieren, bis er in den Flash Modus geht. Das geht natürlich nur, wenn der Timer grad die Schaltung an macht. Dazu ist ein "Always-On Jumper" angebracht. Diesen mit einem Jumper brücken, dann bleibt die Spannung an.
* Optional ist noch ein "Flash Circuit" hinzugekommen. Der ermöglicht das automatische Flashen, genau wie bei NodeMCU - sprich: man braucht nicht mit den Reset und Flash Tastern rumhantieren, sondern die IDE macht das automatisch (über DTR). Dieser Teil ist optional und muss nicht bestückt werden. Zur Software-Entwicklung ist es aber eine gute Idee.
* Auch ist hier noch ein 4-Pin-Connector angebracht. An diesen kann man ein BME280 Modul anstecken, falls jemand diesen Sensor benutzen möchte.
* Es gibt hier auch einen neuen Spannungsteiler zum Messen der Batteriespannung. Dieser besteht aus 2 MOSFETs und einigen Widerständen - alles optimiert auf die Verringerung des Ruhestroms. 
* Der TP4056 fliegt aus ökonomischen Gründen wieder runter. Bei der großen Anzahl an Sensoren (70) zählt jeder Cent, den wir sparen können.
* Ebenso ist der Anschluss für den UART Adapter geändert, so dass er auf die gängigen Adapter passt. Diese haben 6 Pins: DTR, Rx, Tx, leer, leer, GND.

![USB UART Adapter](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/USB%20UART%20Adapter.jpeg)

# Leiterplatte Version 1.2

* Ein TP4506 (LiPo Lade- und Entladeschutzmodul) ist jetzt auf der Platine untergebracht. Damit habe ich im NOKO Projekt gute Erfahrungen gemacht.
* Damit entfällt auch die DC Buchse, da der Akku dann per Micro-USB geladen werden kann.
* Andere Batteriehalterung, um die Größe der Leiterplatte zu minimieren/optimieren, ist per AliAexpress unterwegs. Entsprechenden Footprint erstellt.

![LTL Rev 1.2](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/LTL%20Revision%201.2.jpg)

Diese Leiterplatte habe ich jetzt noch nicht bestellt, sicher findet sich noch irgendwas, was ich vergessen habe oder verbessern kann. Stand: 26.3.2020.

# Leiterplatte Version 1.1
* Fehler der Version 1.0 beseitigt
* Beschriftungsfeld etwas größer
* Diese Version sollte so ohne Änderungen funktionieren. Bestellt sind 3 Stück (bei Aisler), noch nicht gefertigt.
## Update 30.03.2020
* Aisler hat mir die Leiterplatten geschickt, so sehen sie aus:
![LTL Rev 1.1](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/LTL%20Revision%201.1.jpg)
Eine hiervon werde ich wohl aufbauen, aber mehr nicht um Bauteile zu sparen. Es wird eh bald die nächste Revision 2.0 mit Batterie-Tiefentlade-Schutz geben.
## Update 30.02.2020
* Tja, unfassbar, aber wahr, es sind immer noch Fehler in der Leiterplatte. Genaugenommen einer: ich hatte den Chip Enable Pin (CH_PD) nicht auf High gelegt, sondern mit REST und GPIO16 verbunden. Da wacht der ESP natürlich nicht mehr auf vom Deep Sleep.
Nun, gemerkt, gefixt (lässt sich leicht beheben) und in der Version 2.0 kommt das nicht mehr vor.
![LTL Rev 1.1 corr](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/LTL%20Revision%201.1_corr.jpg)

# Leiterplatte Version 1.0
Hier sind mir leider einige Fehler unterlaufen. Das ist bei der ersten Version _immer_ so:
* Der Footprint der Taster war falsch nummeriert. Er hatte 4 Pins, von denen zwei die Nummer 1 und zwei die Nummer 2 hatten. Da im Schaltplan Pin 1 und 2 verbunden sind, waren alle 4 Pins verbunden. Kann man zur Not reparieren.
* Der ESP8266 hatte den Enable Pin nicht auf High gesetzt - hat mich 2 Stunden gekostet, das rauszufinden. :/
* RxD und TxD Beschriftung waren vertauscht

![LTL Rev 1.0](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/LTL%20Revision%201.0.jpg)

# Logger Version 0.1
Dies war der Prototyp

![LTL Rev 0.1](https://github.com/ThomasStolt/LongTermEnvLogger/blob/master/images/LTL%20Revision%200.1.jpg)
