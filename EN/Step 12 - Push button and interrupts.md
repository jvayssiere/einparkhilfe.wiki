Interrupts are a very powerful programming mechanism for making your programs more reactive to events that happen in the outside world. As a matter of facts, there are Arduino programs that are written entirely using interrupts, leaving the loop() function empty!

In this step, we will add a push button. When this button is pressed, a Boolean variable changes value, i.e. becomes true if it was false, and false if it was true. The value of this variable will later control whether the sound is on or off.

**Here's what to do:**

1. Keep the breadboard and the circuits you have already built!
1. Add a push button connected to pin 2.
   * Look at the breadboard diagram below to see how the push button is positioned across the groove in the middle of the breadboard. This is important.
   * One leg of the push button is connected to pin 2
   * The other leg of the push button is connected to ground
1. In your setup() function, declare pin 2 as INPUT_PULLUP. Full [documentation on INPUT_PULLUP](https://www.arduino.cc/en/Tutorial/DigitalPins).
1. Create a function called buttonPressed() and register an interrupt on pin 2 for this function. See [documentation for interrupts](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/).
1. In a new program, create a global Boolean variable that will change value every time the push button is pressed down.
1. In the loop() function, turn all three LEDs on when the variable is true, and off when the variable is false.
1. Also in the loop() function, write the value of the Boolean variable to the Serial output .



**The code:** 

Note: the code below is only here for showing how to work with interrupts, it does not use all the components that we have connected to the board so far. But please keep all components connected, we will need them later!

```C++
const int PUSH_BUTTON = 2;
const int GREEN_LED = 5;
const int YELLOW_LED = 6;
const int RED_LED = 9;

boolean isSoundOn = true;     // By default, sound is on

// This function is called everytime the push button is pressed down
void buttonPressed() {
  // The symbol "!" is the logical negation,
  // i.e. it turns TRUE into FALSE and FALSE into TRUE.
  isSoundOn = !isSoundOn;
}

void setup() {

  // Reading this pin using digitalRead() will return
  // HIGH when the button is NOT pressed!
  pinMode (PUSH_BUTTON, INPUT_PULLUP);

  pinMode (GREEN_LED, OUTPUT);          // The pin the green LED is connected to
  pinMode (YELLOW_LED, OUTPUT);         // Same for the yellow LED...
  pinMode (RED_LED, OUTPUT);            // ... and for the red LED.

  // Registers an interrupt for the push button: the function buttonPressed
  // will be called everytime the button is pressed, i.e. when the value of
  // the digital input for pin PUSH_BUTTON goes from HIGH to LOW
  // (which is why we use FALLING as the interrupt mode)
  // This happens regardless of where the program is at when the interrupt comes in
  attachInterrupt(digitalPinToInterrupt(PUSH_BUTTON), buttonPressed, FALLING);

  Serial.begin(115200);
}

void loop() {

  // Print value of variable to the serial output
  Serial.print("Sound is: ");
  if (isSoundOn) {
    Serial.println("ON");
  } else {
    Serial.println("OFF");
  }

  // Update LEDs in one go
  digitalWrite(GREEN_LED, isSoundOn);
  digitalWrite(YELLOW_LED, isSoundOn);
  digitalWrite(RED_LED, isSoundOn);

  delay(100);

  return;
}
```

**Wiring diagram**
[![Wiring diagram step 12](Images/step12_wiring_diagram.png)](Images/step12_wiring_diagram.png)

**Troubleshooting tips:**

* The push button my exhibit "rebound", meaning that it closes and opens multiple times for one button press by the user. This will result in the button behaving unreliably for the user.

**Next Step:** [Step 13 - Temperature sensor](Step-13---Temperature-and-humidity-sensor)
