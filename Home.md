# LongTermEnvLogger

## Projektziel

Der "LongTermEnvLogger" (Long Term Environment Logger) ist ein kleines IoT ("Internet of Things") Gerät, welches über einen langen Zeitraum die Temperatur messen und an einen zentralen Server schicken kann. Dabei soll die gesamte Lösung die folgenden Eigenschaften haben:
* Batteriebetrieb über einen möglichst langen Zeitraum
* Kostengünstig, um auch Gebäude mit sehr vielen Räumen überwachen zu können

## Aufbau in Phasen
Solch eine Lösung bietet viele verschiedene Möglichkeiten. Es können neben Temperatur auch z.B. die Luftfeuchtigkeit oder die Luftqualität gemessen werden. Um dem "Feature Creep" hier zu stoppen, wird dieses Projekt in eine Phase I "Minimum" und Phase X "Comfort" eingeteilt.
Die Phase I beschreibt das Minimum, was eine solche Lösung bieten soll um sie möglichst schnell an den Start zu bekommen.
Alles, was ein "nice to have" ist, wird in spätere Phasen geschoben. Somit kann die Phase X dann später auch in mehrere Phasen aufgeteilt werden.

## Definition Phase I
* Es wird nur die Temperatur gemessen und alle 5 Minuten an einen zentralen Server geschickt.
* Es wird auf fertige Software gesetzt (iobroker oder NodeRED, MariaDB und Grafana
* Zu entscheiden wäre, ob es sinnvoll ist die Batterieübewachung auch in diese Phase zu nehmen. Ansonsten stirbt das Gerät irgendwann, ohne, dass es eine Vorwarnung gibt.

## Definition Phase X
Hier gehen alle Ideen rein, die eine erweiterte Funktionalität und Komfort bieten.
### Verlängerung der Batterielaufzeit
* Speichern der Daten in RTC Speicher (https://youtu.be/r-hEOL007nw) und nur selten senden
* Stromversorgung ausschalten und mittels Low-Power-Timer einschalten (https://youtu.be/TSbEN4bdt7I, https://youtu.be/TSbEN4bdt7I and https://www.kevindarrah.com/wiki/index.php?title=File:TrigBoardV7.pdf)

## Software Update OTA
* Möglichkeit, die Software der einzelnen Logger OTA upzudaten




