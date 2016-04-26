## Matériel nécessaire
* carte arduino
* jumper
* breadboard
* LED
* Resistance

## Port serie et tick
Pour lire le port série de la carte arduino sur son PC, lancer les commandes suivantes:

```
$ sudo python
>>> from serial import Serial
>>> serial_port = Serial(port='/dev/{ttyPortUSB}', baudrate=9600)
>>> serial_port.readline()
```
