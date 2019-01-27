Let's now take a look at the source code of the Blink example and modify it a little 
before uploading it againto the Arduino board. 

**Here's what to do:**

1. Modify the source code of the “Blink” program to make the on-board LED blink faster.
1. Tip: in the loop() function, look out for the calls to function delay()
1. Re-upload the program and watch the result.


**The code:** 
```C++
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);			     // wait 0.1 second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(200);                        // wait 0.2 second
}
```

**Troubleshooting tips:**
* Did you re-upload the program after modifying it? Did the upload complete successfully?
* Does the LED appear to be always on? It could be that you made the LED blink so fast (more than 60 times a second) that your eye cannot even see it blink! This is a phenomenon known as [Flicker fusion threshold](https://en.wikipedia.org/wiki/Flicker_fusion_threshold).

**Next Step:** [Step 4 - External LED](Step-4---Use-Blink-with-one-external-LED-and-a-breadboard)