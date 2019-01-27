Let's add a LCD display to our circuit so that we can see the values measured even when the Arduino board is not connected to a laptop.

After all, the board is usually only connected to a laptop when developing and testing. In "production", the Arduino board is typically powered from a battery or from a USB powerbank.


**Here's what to do:**

1. Connect the LCD display to your existing circuit as follows:
   * Vcc of the LCD display to +5V of the Arduino
   * GND of the LCD display to GND of the Arduino
   * SDA of the LCD display to A4 of the Arduino
   * SCL of the LCD display to A5 of the Arduino
1. Download [the zip file for the required library](https://github.com/fdebrabander/Arduino-LiquidCrystal-I2C-library/archive/master.zip).
1. In menu “Sketch” of the Arduino IDE, choose “Include Library” and then “Add .ZIP file” and choose the zip file you just downloaded.
1. Again in the Arduino IDE, in menu Files -> Examples, a new folder has appeared at the bottom with example programs for the LCD screen. Try Arduino-LiquidCrystal-I2C-Library -> HelloWorld. Upload the program and check that the LCD display works.
1. Look at the program and try to understand how it works. Note the two #include statements at the top for including the two libraries required (library “Wire” is already installed).
1. Modify your program so that the distance measured by the ultrasound sensor is displayed on the LCD display

**The code:** 
```C++
// the library for I2C communication between the microcontroller and the LCD display
#include <Wire.h>

// The library for controlling the LCD display
#include <LiquidCrystal_I2C.h>

// Initialises the library for talking to the LCD display.
// On the Arduino Uno, SCL is connected to pin A5, SDA to pin A4
LiquidCrystal_I2C lcd(0x27, 16, 2);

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

  // Now let's initialize the LCD display
  lcd.begin();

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

  // Updates the LCD display
  lcd.clear();
  lcd.setCursor (0, 0);
  lcd.print("Distance:     cm");
  lcd.setCursor(10, 0);
  lcd.print(distance);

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

  delay(1000);

  return;
}
```

**Wiring diagram**

**Note:** On the wiring diagram below, the blue LCM1602 board is shown as separate from the actual LCD display. In reality, the LCM1602 is most likely already mounted at the back of your LCD display.

[![Wiring diagram step 11](Images/step11_wiring_diagram.png)](Images/step11_wiring_diagram.png)

**Troubleshooting tips:**
* If nothing appears on the display, it could be because the contrast of the display is too low. For adjusting the contrast of the display, use a small screwdriver for adjusting the small poti at the back of the display.

**Next Step:** [Step 12 - Interrupts](Step-12---Push-button-and-interrupts)
