We have now connected a sensor (the ultrasound distance measurement sensor) and actuators (the three LEDs) to our Arduino board. We have also written software for reading data from the sensor and turning the LEDs on and off.

Let's now write a piece of software that closes the loop between actuators and sensors: we are going to **turn the traffic lights LEDs on or off based on the distance measured by the sensor**.

We do not need any new hardware for this, only a few extra lines of code.

In order to keep our code tidy and easy to understand for others (and for ourselves), we will create a function that contains everything that has to do with requesting a distance measurement from the ultrasound sensor. Then we will call this function from the loop() function when we need a distance measurement.

More on Arduino functions [here](https://www.arduino.cc/en/Reference/FunctionDeclaration)


**Here's what to do:**

1. Keep the breadboard and the circuits you have already built.
1. Create a function called “readDistance()” that requests a distance measurement from the ultrasound sensor and returns the distance measured in centimeters.

1. Use this code together with the previous code for the traffic light such that:
   * When the distance is < 10 cm, the red LED is on
   * When the distance is between 10 and 50cm, the yellow LED is on
   * When the distance is greater than 50cm, the green LED is on.


**The code:** 
```C++
// The variables below represent the pins of the Arduino
// that we use for connecting to the various external components.
// Since the value of these variables will not change during
// the execution of the program, we declare them as 'const'.
const int GREEN_LED = 5;
const int YELLOW_LED = 6;
const int RED_LED = 9;

const int ECHO = 10;
const int TRIGGER = 11;

void setup() {
  // Pin on which we request a distance measurement
  // from the ultrasound distance sensor
  pinMode (TRIGGER, OUTPUT);

  // Pin on which we receive a distance measurement
  // from the ultrasound distance sensor
  pinMode (ECHO, INPUT);

  // Our three LEDs
  pinMode (GREEN_LED, OUTPUT);
  pinMode (YELLOW_LED, OUTPUT);
  pinMode (RED_LED, OUTPUT);

  // Trigger is low by default
  digitalWrite (TRIGGER, LOW);

  // Initialises the serial connection with the laptop
  Serial.begin(115200);
}

// This function reads the distance from the ultrasound distance
// sensor and returns it as an integer number of centimeters

int readDistance() {
  // Triggers a measurement by holding the trigger line
  // high for 15 microseconds (minimum is 10)
  digitalWrite(TRIGGER, HIGH);
  delayMicroseconds(15);
  digitalWrite(TRIGGER, LOW);

  // Waits for a high pulse on the echo line
  // (i.e. line going from low to high then back to low)
  // and measure its duration in microseconds
  int lengthOfThePulseInMicroseconds = pulseIn(ECHO, HIGH);

  // According to the datasheet, dividing the length of the pulse in microseconds
  // by 58 gives us the distance measured in centimeters.
  // Since the result of the division operation below is stored in a variable
  // of type 'int', we only keep the integer part of the number
  // (we discard anything after the decimal point)
  int distanceMeasured = lengthOfThePulseInMicroseconds / 58;

  return distanceMeasured;
}

void loop() {
  int distance = readDistance();

  // Prints out distance measured to the serial output
  Serial.print("Distance = ");
  Serial.print(distance);
  Serial.print(" cm. ");

  if (distance < 10) {
    // Red LED is on, all other LEDs are off
    digitalWrite (GREEN_LED, LOW);
    digitalWrite (YELLOW_LED, LOW);
    digitalWrite (RED_LED, HIGH);
    Serial.print ("Red");
  } else if ((distance >= 10) && (distance < 50)) {
    // Yellow LED is on, all other LEDs are off
    digitalWrite (GREEN_LED, LOW);
    digitalWrite (YELLOW_LED, HIGH);
    digitalWrite (RED_LED, LOW);
    Serial.print ("Yellow");
  } else {
    // Green LED is on, all other LEDs are off
    digitalWrite (GREEN_LED, HIGH);
    digitalWrite (YELLOW_LED, LOW);
    digitalWrite (RED_LED, LOW);
    Serial.print ("Green");
  }
  Serial.println(" is on.");

  delay(500);

  return;
}
```

**Wiring diagram**
Exactly the same as for Step 7, nothing has changed.


**Troubleshooting tips:**
* ...

**Next Step:** [Step 9 - The buzzer](Step-9---Add-a-buzzer)

