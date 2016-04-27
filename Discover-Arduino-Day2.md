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

````
void draw() {
  arduino.digitalWrite(ledPin, Arduino.HIGH);
  delay(1000);
  arduino.digitalWrite(ledPin, Arduino.LOW);
  delay(1000);
}
````


*Don't forget to set the pinMode to output in the setup `arduino.pinMode(13, Arduino.OUTPUT);

### Cubic Leds ([cubic](https://github.com/antoinezaz/arduiland/blob/master/cubic/cubic.ino))

This practice show who to display message on a display letter by letter.

In the setup, we have to the following monMode : 

````
  pinMode(SER_PIN, OUTPUT);
  pinMode(RCLK_PIN, OUTPUT);
  pinMode(SRCLK_PIN, OUTPUT);
````

then call two méthode : 
* clearRegisters() : clear the information to display
* writeRegisters() : Allow to display the information

Detail of clearRegisters : 

````
void clearRegisters() {
  for (int i = numbOfRegisterPins - 1; i >= 0; i--) {
    registers[i] = LOW;
  }
}
````

Detail of writeRegister : 

````
void writeRegisters() {
  digitalWrite(RCLK_PIN, LOW);
  for (int i = numbOfRegisterPins - 1; i >= 0; i--) {
    digitalWrite(SRCLK_PIN, LOW);
    int val = registers[i];
    digitalWrite(SER_PIN, val);
    digitalWrite(SRCLK_PIN, HIGH);
  }
  digitalWrite(RCLK_PIN, HIGH);
}
````

In the function loop, we have to in first initialize each LED of the display like this:


`setRegisterPin(numberOfLed, LOW);`


Then we can set each led to write message with letters.