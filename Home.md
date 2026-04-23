# LongTermEnvLogger

## Project Update - 22nd April 2026

This has become a much larger project than expected ;) The current state is now:
- it is not feasible to regularly re-charge 70+ sensors in a large building
- the maximum runtime of an 18650 cell (if you buy a good one) is 3-4 months, with a 5 minute interval for measurements
- only feasible option is to add a solar cell to each sensor. That requires "Energy Harvesting", which is a whole field of its own!
- currently a promising test is running the AEM10941 from e-peas, originating out of Belgium
- I am using a module built by Jasper Sikken (https://blog.tindie.com/2021/05/harvesting-solar-for-lithium-ion-capacitors/)
- I managed to order 2 boards, since then Tindie is down, for about a week now
- Jasper has documented this on his Github https://github.com/jrsikken/AEMLION/


## Project Goal

The "LongTermEnvLogger" (Long Term Environment Logger) is a small IoT ("Internet of Things") device that can measure the temperature over a long period of time and send it to a central server. The entire solution should have the following properties
* Battery operation over as long a period as possible
* Cost-effective, so that buildings with a large number of rooms can also be monitored

## Phases
Such a solution offers many different possibilities. In addition to temperature, humidity or air quality can also be measured, for example. To account for the inevitable "feature creep" here, this project is divided into a Phase I "Minimum" and Phase X "Comfort".
Phase I describes the minimum that such a solution should offer in order to get it up and running as quickly as possible.
Everything that is a "nice to have" is pushed to later phases. This means that phase X can be split into several phases later on.

## Definition of phase I
* The temperature is measured and sent to a central server every 5 minutes.
* The rest of the time the microcontroller is in deep sleep mode to save energy.
* There is a deep discharge protection on the board to protect the batteries (LiPo) from damage.
* Ready-made software is used (iobroker or NodeRED, MariaDB and Grafana)
* It should be decided whether it makes sense to include battery voltage monitoring in this phase. Otherwise the device will die at some point without warning.

## Definition of phase I+
All ideas that offer extended functionality and convenience go in here.
### Extension of the battery life
* Save the data in RTC memory (https://youtu.be/r-hEOL007nw) and only send it rarely
* Switch off the power supply and switch it on using the low-power timer (https://youtu.be/TSbEN4bdt7I, https://youtu.be/TSbEN4bdt7I and https://www.kevindarrah.com/wiki/index.php?title=File:TrigBoardV7.pdf)

## Software
* Management software that provides an overview of the LTLs
** Sequence no. | Room no. | Last contact | Last temperature | Last battery status* | SW version
* Possibility to update the software of the individual loggers OTA
