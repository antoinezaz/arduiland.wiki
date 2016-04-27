## Discover Arduino Day 2

### Interuptor Button ([blink](https://github.com/antoinezaz/arduiland/blob/master/blink/blink.ino))

When the button is pushed, turn on or off the LED, using the method attachInterrupt to catch the pressed button.

In Setup:

` attachInterrupt(0, blink, CHANGE); `

Create method blink: 
```  
void blink() {
  //Serial.println("change");
  state = !state;
}
```
In method loop, write on the digit led to turn on or off the LED:

` digitalWrite(led, state);`

### Processing ([processing](https://github.com/antoinezaz/arduiland/blob/master/processing/processing.pde))

Write an arduino program with Java.
Use the processing IDE, and download arduino and ... library.
init usb port arduino:

` arduino = new Arduino(this, Arduino.list()[{numPortUsbUsed}], 57600); `

you can check the usb list with:

`println(Arduino.list()); `

The method draw corresponding to the method loop in arduino. So now, we can turn on and turn off the LED*:

```
void draw() {
  arduino.digitalWrite(ledPin, Arduino.HIGH);
  delay(1000);
  arduino.digitalWrite(ledPin, Arduino.LOW);
  delay(1000);
}
```

*Don't forget to set the pinMode to output in the setup `arduino.pinMode(13, Arduino.OUTPUT);

### Cubic Leds ([cubic](https://github.com/antoinezaz/arduiland/blob/master/cubic/cubic.ino))

