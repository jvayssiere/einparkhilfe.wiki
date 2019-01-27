Let's now expand on the example from step 4 and create traffic lights.

**Here's what to do:**

1. Similar to what you did with the red LED in the previous step, add a yellow LED connected to pin 6 and a green LED connected to pin 5.
1. Modify the program by adding more delay() and digitalWrite() commands for simulating traffic lights. For example, make each light remains on for one second while the other two are off.

   Tip: start creating constants (such as LED_RED, LED_YELLOW, etc.) for holding the names of the different pins.

**The code:** 
```C++
const int GREEN_LED = 5;
const int YELLOW_LED = 6;
const int RED_LED = 9;

void setup() {
  pinMode (GREEN_LED, OUTPUT);
  pinMode (YELLOW_LED, OUTPUT);
  pinMode (RED_LED, OUTPUT);
}

void loop() {
  // Red LED is on, all other LEDs are off
  digitalWrite (GREEN_LED, LOW);
  digitalWrite (YELLOW_LED, LOW);
  digitalWrite (RED_LED, HIGH);
  delay (1000);

  // Yellow LED is on, all other LEDs are off
  digitalWrite (GREEN_LED, LOW);
  digitalWrite (YELLOW_LED, HIGH);
  digitalWrite (RED_LED, LOW);
  delay (1000);

  // Green LED is on, all other LEDs are off
  digitalWrite (GREEN_LED, HIGH);
  digitalWrite (YELLOW_LED, LOW);
  digitalWrite (RED_LED, LOW);
  delay (1000);
}
```

**Wiring diagram**
[![Wiring diagram step 5](Images/step5_wiring_diagram.png)](Images/step5_wiring_diagram.png)

**Troubleshooting tips:**
* Are you using the right pins on the Arduino?
* Are all the LEDs oriented with their long leg towards the Arduino?
* Are all resistors the right value?

**Next Step:** [Step 6 - Serial](Step-6---Communicate-with-the-laptop-over-USB)


