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
