## Discover Arduino (day 1)

**Material needed:**  
* Arduino card (UNO model)
* Jumpers
* Breadboard
* LEDs
* Resistors

#### Proc timer (<a href="https://github.com/antoinezaz/arduiland/tree/master/bigBen">Bigben</a>):

Display the time from the processor to work by using <a href="http://www.arduino.cc/en/Reference/Micros">`micros()`</a> method: 

```
void loop() {
    unsigned long timeEnd = micros();
    ...
}
```

#### Cross lights (<a href="https://github.com/antoinezaz/arduiland/tree/master/fireintheall/exo-feu">FireInTheHole</a>):

Make two traffic lights with six LEDs (red, orange and green) on the breadboard:

<img src="https://github.com/antoinezaz/arduiland/blob/master/medias/IMG_20160426_151448.jpg" width="360"/>    
([See the mp4 video](https://github.com/antoinezaz/arduiland/blob/master/medias/VID_20160426_124019.mp4))

#### Brightness fade (<a href="https://github.com/antoinezaz/arduiland/blob/master/brigthness/fadeLED">FadeLED</a>):

Turn on/off a LED on breadboard in fade in/out transition.  
Use `analogWrite(led, brightness);` where `brightness` is decremented.

#### Serial port & Tick (<a href="https://github.com/antoinezaz/arduiland/tree/master/mowgly">Mowgly</a>):
  
To read the card's serial port from PC, use the following command in Python:  

```
$ sudo python
>>> from serial import Serial
>>> serial_port = Serial(port='/dev/{ttyPortUSB}', baudrate=9600)
>>> serial_port.readline()
```
*Output:*   
```
>>> serial_port.readline()
12
>>> serail_port.readline()
14
``` 


