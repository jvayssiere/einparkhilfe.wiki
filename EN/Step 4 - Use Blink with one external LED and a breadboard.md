Let's now use a breadboard for connecting external electronic components to our Arduino board.



**Here's what to do:**

1. Save the Blink program you modified at Step 2 under a different name, e.g. “MyBlink”
1. Modify the program (in three places) so that it uses pin 9 instead of pin “LED_BUILTIN”
1. Use a breadboard for connecting a red LED and a 220 Ohm resistor to pin 9. See wiring diagram below.

   If you are not familiar with breadboards, [check out this breadboard tutorial at SparkFun](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all). 

   The resistor is here for limiting the amount of electrical current that flows through the LED, otherwise the excessive current would damage the LED.  

   The color rings on your 220 Ohm resistor are red-red-black-black-brown.  

   One leg of the LED is longer than the other. The longer led is the one connected to the Arduino, the shorter leg is connected to the resistor.  

1. Upload the program, watch the red LED blink.
1. Add a global variable to your program for storing the name of the pin the LED is connected to. This way, you will only need to modify your program in one place, should you decide to use another output pin.


**The code:** 
```C++
int pinWithLED = 9;

void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(pinWithLED, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(pinWithLED, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);                        // wait 0.1 second
  digitalWrite(pinWithLED, LOW);    // turn the LED off by making the voltage LOW
  delay(200);                        // wait 0.2 second
}
```

**Wiring diagram**
[![Wiring diagram step 4](Images/step4_wiring_diagram.png)](Images/step4_wiring_diagram.png)

**Troubleshooting tips:**
* Is the LED connected with the longer leg towards the output pin of the Arduino? If you are not sure, flip the LED around and try again.
* Is the resistor the right value?
* Did you modify the pin name in all three places where it appears (one in function setup(), twice in function loop())?
* Are you using a breadboard that has a gap in the middle of the power bus lines (the long lengthwise lines on the edge of the breadboard)?. Then make sure all your connections use the same portion of the bus line, or bridge the gap in the bus lines using a small wire.

**Next Step:** [Step 5 - Traffic lights](Step-5---Create-and-program-traffic-lights)
  