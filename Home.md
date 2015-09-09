#Temperatursensor LM76

##Anschluss

###Power:
- Pin 8 -> 3V3
- Pin 4 -> GND

###Datenverbindung (I2C):
- Pin 1 -> SDA
- Pin 2 -> SCL

###Adresseinstellung:
Wir der Sensor nach der folgenden Auflistung angeschlossen, so kann er unter der `Adresse: 0x48` angesprochen werden.
- Pin 6 -> GND
- Pin 7 -> GND

##Hinweis
Unbedingt den im Datenblatt angegebenen Kondensator (0.1uF) zwischen VCC und GND verwenden, sonst wird ein falscher Temperaturwert angezeigt.

##Datenblatt
[Texas Instruments LM76](http://www.ti.com/lit/ds/symlink/lm76.pdf)

