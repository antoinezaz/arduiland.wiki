## Discover Arduino Day 2

### Interuptor Button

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

### Processing

Write an arduino program with Java.
Use the processing IDE, and download arduino and ... library.

