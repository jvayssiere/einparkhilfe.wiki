So far we have seen that the USB cable that connects the Arduino board to the laptop can be used for powering up the Arduino board and also for uploading programs to the Arduino board.

But it can also be used **while a program is running for sending and receiving information between the Arduino board and the laptop**. This is a very, very useful feature since this is about the only way to debug Arduino program as they are running. 

Here we will modify the traffic light program for sending information to the laptop about which LEDs are on.

**Here's what to do:**

1. Keep the breadboard and the circuits you have already built.
1. Modify the program from Step 5 so that:
   * The setup() function initializes the serial connection.  
   * The loop() function sends the text string “RED”, “YELLOW” or “GREEN” for each change of traffic lights.  
   
   The Arduino example program “01.Basics -> DigitalReadSerial shows you how to initialize and write to the serial connection.  

1. In the Arduino IDE, open the Serial Monitor window under Tools -> Serial Monitor.
1. In the Serial Monitor window, use the drop-down menu at the bottom to adjust the speed of the connection so that it matches the speed of the connection initialised in the setup() function of your Arduino program (115200 in the example below). You should see the text strings come in as the LEDs change.

**The code:** 
```C++
const int GREEN_LED = 5;
const int YELLOW_LED = 6;
const int RED_LED = 9;

void setup() {
  pinMode (GREEN_LED, OUTPUT);
  pinMode (YELLOW_LED, OUTPUT);
  pinMode (RED_LED, OUTPUT);

  Serial.begin(115200);
}

void loop() {
  // Red LED is on, all other LEDs are off
  digitalWrite (GREEN_LED, LOW);
  digitalWrite (YELLOW_LED, LOW);
  digitalWrite (RED_LED, HIGH);
  Serial.println("Red");
  delay (1000);

  // Yellow LED is on, all other LEDs are off
  digitalWrite (GREEN_LED, LOW);
  digitalWrite (YELLOW_LED, HIGH);
  digitalWrite (RED_LED, LOW);
  Serial.println("Yellow");
  delay (1000);

  // Green LED is on, all other LEDs are off
  digitalWrite (GREEN_LED, HIGH);
  digitalWrite (YELLOW_LED, LOW);
  digitalWrite (RED_LED, LOW);
  Serial.println("Green");
  delay (1000);
}
```

**Wiring diagram**

Same as for Step 5, nothing has changed.

**Troubleshooting tips:**

* Double-check that the speed at which data is sent (the parameter you pass in the call to Serial.begin()) matches the speed at which data is received (which you select in the Serial Monitor window). In the example above, the speed is 115200.

**Next Step:** [Step 7 - Ultrasound sensor](Step-7---Using-the-ultrasound-sensor)

