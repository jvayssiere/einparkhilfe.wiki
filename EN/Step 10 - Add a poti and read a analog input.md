So far we have only seen **digital** inputs and outputs. These are ports which can only take two values: HIGH or LOW. In electrical terms, HIGH is +5V on the Arduino Uno (because the micro controller is powered from a 5V power supply) and LOW is 0V.

Let's now use a analog input for reading an arbitrary voltage between 0V and +5V. We will add an electronic component for controlling the voltage on one of the analog input pints, read this value and use it for adjusting the pitch of the buzzer.


**Here's what to do:**

1. Add a potentiometer that acts as a [voltage divider](https://learn.sparkfun.com/tutorials/voltage-dividers/all) between +5V and GND. Read the voltage using analog input pin A1. This way, the voltage on pin A1 will change between 0V and 5V depending on the position of the knob of the poti.

The wiring is as follows:

   * Connect the middle pin of the poti to Arduino pin A1
   * Connect one of the outside pins of the poti to +5V of the Arduino
   * Connect the other outside pin of the poti to GND of the Arduino

1. Make sure to declare pin A1 as INPUT in the setup() function.
1. In loop(), read the value of the pot using function [analogRead()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/). 
1. Use the value read (which is between 0 and 1023) for changing the frequency of the buzzer between, for example, 100 and 1000 Hz. The function [map()](https://www.arduino.cc/reference/en/language/functions/math/map/) allows you to easily convert a value within a range to a value within another range.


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

const int BUZZER = 7;

const int POTI = A1;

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

  // Pin to which the buzzer is connected.
  pinMode (BUZZER, OUTPUT);
  // Buzzer silent by default
  noTone(BUZZER);

  // Analog input for reading the position of the potentiometer
  pinMode (POTI, INPUT);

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
  // Reads the position of the potentiometer (poti) and updates the
  // frequency of the buzzer accordingly somewhere between 100 and 1000Hz
  // The function analogRead returns a value between 0 and 1023. That's 
  // because the ADC (Analog Digital Converter) of the microcontroller has 
  // a resolution of 10 bits hence 2^10 = 1024 possible values.
  // The function "map" scales the value between 0 and 1023 linearly 
  // to a value between 100 and 1000
  int pitch = map (analogRead(POTI), 0, 1023, 100, 1000);

  // Requests a reading of the distance from the ultrasound sensor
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
    Serial.print ("Buzzer is on. Red is on.");
    tone(BUZZER, pitch); // Buzzer is on
  } else if ((distance >= 10) && (distance < 50)) {
    // Yellow LED is on, all other LEDs are off
    digitalWrite (GREEN_LED, LOW);
    digitalWrite (YELLOW_LED, HIGH);
    digitalWrite (RED_LED, LOW);
    Serial.print ("Buzzer is off. Yellow is on.");
    noTone(BUZZER); // Buzzer is off
  } else {
    // Green LED is on, all other LEDs are off
    digitalWrite (GREEN_LED, HIGH);
    digitalWrite (YELLOW_LED, LOW);
    digitalWrite (RED_LED, LOW);
    Serial.print ("Buzzer is off. Green is on.");
    noTone(BUZZER); // Buzzer is off
  }

  Serial.print(" pitch is ");
  Serial.print(pitch);
  Serial.println(" Hz.");

  delay(100);

  return;
}
```

**Wiring diagram**
[![Wiring diagram step 10](Images/step10_wiring_diagram.png)](Images/step10_wiring_diagram.png)

**Troubleshooting tips:**
* Check the wiring of the poti.
* If nothing else helps, choose a different analog input port and modify the program accordingly.

**Next Step:** [Step 11 - LCD display](Step-11---Add-a-LCD-display)

