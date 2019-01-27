In this step we add the ultrasound distance measurement sensor to our circuit. 


**Here's what to do:**

On the breadboard:

1. Keep the breadboard and the circuits you have already built!
1. Add the ultrasound sensor such that:
   * Pin GND of the sensor is connected to one of the GND pins of the Arduino
   * Pin Vcc of the sensor is connected to the +5V power supply of the Arduino
   * Pin Trig of the sensor is connected to pin 11 of the Arduino
   * Pin Echo of the sensor is connected to pin 10 of the Arduino

   Tip: Connect the ultrasound sensor to the breadboard using long male-female jumper wires. This way, you have more freedom for making the sensor point in an arbitrary direction.

Write a new program (save it under a different name) such that:  

1. In function setup()
   * Declare pin 10 as input and pin 11 as output.
   * Create the serial connection to the laptop
   * Set pin 11 to LOW
1. In function loop()
   * Make the pin 11 HIGH for 15 microseconds (use function delayMicroseconds()).
   * Read the length of the pulse on pin 10 using the function pulseIn().

      Documentation for the pulseIn() function at https://www.arduino.cc/reference/en/language/functions/advanced-io/pulsein/

   * Divide the length of the pulse by 58 for getting the distance in centimeters.

1. Open the Serial Monitor on your laptop to see the distance measurements coming from the sensor.

**Background info: Where does the value "58" come from?**

Sound travelling through the air has a speed of around 343 m/s at 20°C. This implies that sound takes about 29 microseconds for travelling one centimetre.

As the ultrasonic sensor measures the time (in microseconds) that the ultrasound wave takes for travelling from the sensor to an object and back to the sensor again, we have to divide the distance measured by 2 in order to obtain the one-way distance.

So dividing the measured pulse by 29 (to convert microseconds to cm) and 2 (to get only one way) is the same as dividing it by 58.

**The code:** 
```C++

const int ECHO = 10;
const int TRIGGER = 11;

void setup() {
  pinMode (TRIGGER, OUTPUT);            // Pin on which we request a distance measurement from the ultrasound distance sensor
  pinMode (ECHO, INPUT);                // Pin on which we receive a distance measurement from the ultrasound distance sensor

  digitalWrite (TRIGGER, LOW);          // Trigger is low by default

  Serial.begin(115200);
}

void loop() {

  // Triggers a measurement by holding the trigger line high for 15 microseconds (minimum is 10)
  digitalWrite(TRIGGER, HIGH);
  delayMicroseconds(15);
  digitalWrite(TRIGGER, LOW);

  // Waits for a high pulse on the echo line (i.e. line going from low to high then back to low)
  // and measure its duration in microseconds
  int lengthOfThePulseInMicroseconds = pulseIn(ECHO, HIGH);

  // According to the datasheet, dividing the length of the pulse in microseconds
  // by 58 gives us the distance measured in centimeters.
  // Since the result of the division operation below is stored in a variable
  // of type 'int', we only keep the integer part of the number (we discard anything after the decimal point)

  int distance = lengthOfThePulseInMicroseconds / 58;

  Serial.print("Distance = ");
  Serial.print(distance);
  Serial.println(" cm.");

  delay(2000);

  return;
}
```

**Wiring diagram**
[![Wiring diagram step 7](Images/step7_wiring_diagram.png)](Images/step7_wiring_diagram.png)


**Troubleshooting tips:**
* Check the wiring of the ultrasound sensor.

**Next Step:** [Step 8 - Close the loop](Step-8---Create-a-new-function-and-close-the-loop)
