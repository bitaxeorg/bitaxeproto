bitaxeProto miner with quad Block Proto MC3 ASICs
![](doc/render.png)

It is still an untested prototype! Don't build this expecting it to work yet.


- [Open Hardware License](LICENSE); Real Open Source.
	- [KiCAD](https://kicad.org) design files. 
- Six Proto MC3 ASICs in series (rev 1104x), on the back of the board under a 60 mm extrusion heatsink
	- Each MC3 is nominally 1.12V with approx 675 GH/s.
- 11-13V XT30 input voltage
- TPS546D24S single-phase voltage regulator, about 6.7V output (up to 7.8V) for the six-chip series stack
	- The voltage regulator backside power plane is exposed to hopefully thermally bond it with the main heatsink.
- TPS546D24 backside busbar to cool the voltage regulator from the main heatsink.
- Fan controlled from the ESP32
- ESP32S3 for [esp-miner](https://github.com/bitaxeorg/esp-miner) support.
- On-board 1.91" 240x536 AMOLED (RM67162, QSPI) on a 33-pin FPC connector, with two side buttons on the top edge to change screens
- Gerbers _not_ provided to discourage side hacks and AliEx slop. HMU if you need help generating gerbers with KiCad.

©️ [bitaxeorg](https://bitaxe.org)