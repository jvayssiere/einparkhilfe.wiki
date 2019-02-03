Bisher haben wir ausschließlich digitale Ein- und Ausgänge verwendet.
Diese Pins können nur zwei Werte annehmen/erkennen: `HIGH` oder `LOW`.
`HIGH` entspricht beim Arduino +5V (da der Mikrocontroller mit 5V versorgt wird) und `LOW` 0V.

In diesem Schritt lernst du, wie du einen analogen Eingang nutzen kannst,
um eine beliebige Spannung zwischen 0 und +5V zu lesen,
um mit dem Wert die Frequenz des Summmers zu ändern.

### Folge den Schritten:

1. Füge ein Potentiometer zu deinem Schaltkreis hinzu. Das Potentiometer dient als Spannungsteiler zwischen 0V und +5V.
Das bedeuted, dass je nach Drehposition zwischen 0 und +5V am Ausgang des Potentiometers anliegen.
Diesen Wert kann man dann mit einem analogen Eingang am Arduino lesen.
   * Verbinde die Mitte des Potentionmeters mit Pin A1 am Arduino
   * Verbinde eine Seite des Potentionmeters mit +5V am Arduino
   * Verbinde die andere Seite des Potentionmeters mit GND am Arduino
1. Deklariere A1 als `INPUT` in der `setup()` Funktion.
1. Lies die Spannung mit [`analogRead()`](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/) in der `loop()` Funktion. 
1. Nutze den Wert (der zwischen 0 und 1023 liegt), um die Frequenz des Summers z.B. zwischen 100 und 1000 Hz zu ändern.
    * Die Funktion [`map()`](https://www.arduino.cc/reference/en/language/functions/math/map/) macht es recht einfach,
    einen Wert von einem Wertebreich auf einen anderen abzubilden.


### Der Code:
```C++
const int LED_GRUEN = 5;
const int LED_GELB = 6;
const int LED_ROT = 9;

const int ECHO = 10;
const int TRIGGER = 11;

const int SUMMER = 7;

const int POTI = A1;

void setup() {
  // Initialisieren der Pins für den Ultraschallsensor
  pinMode (TRIGGER, OUTPUT);
  pinMode (ECHO, INPUT);

  // Die drei LEDs
  pinMode (LED_GRUEN, OUTPUT);
  pinMode (LED_GELB, OUTPUT);
  pinMode (LED_ROT, OUTPUT);

  // Trigger Pin auf LOW schalten
  digitalWrite (TRIGGER, LOW);

  // Pin, mit dem der Summer verbuden ist
  pinMode (SUMMER, OUTPUT);
  // Deaktiviert den Summer am Anfang
  noTone(SUMMER);
  
  // Analoger Eingang, der die Spannung des Potentiometers ausließt
  pinMode (POTI, INPUT);

  // Initialisieren der Seriellen Verbindung zum Laptop
  Serial.begin(115200);
}

// Diese Funktion misst die Distanz mit Hilfe des Ultraschallsensors
// und gibt sie als 'int' (Ganzzahl) zurück.

// Die Deklaration der Funktion mit 'int messeDistanz() { ... }' drückt aus,
// dass diese Funktion einen Wert vom Typ int zurück gibt
int messeDistanz() {
  // Hier wird die Messung angestossen,
  // indem der Trigger Pin für 15 Mikrosekunden auf HIGH geschaltet wird.
  digitalWrite(TRIGGER, HIGH);
  delayMicroseconds(15);
  digitalWrite(TRIGGER, LOW);
  
  // Hier wird auf einen HIGH Impuls (die Spannung geht von LOW zu HIGH, fällt dann wieder von HIGH zu LOW) am Echo Pin gewartet
  // Und gemessen (in Mikrosekunden), wie lange die Spannung auf HIGH war. 
  int laengeImpuls = pulseIn(ECHO, HIGH);
  
  // Wir speichern die berechnete Distanz in einer Variable vom Typ 'int' (Ganzzahl)
  // So behalten wir nur die Distanz in cm (und verwerfen die Nachkommastellen)
  int distanz = laengeImpuls / 58;

  return distanz;
}

void loop() {
  // Ließt die Position des Potentiometers und wandelt den Wert in eine Frequenz zwischen 100 und 1000 Hz
  // Die Funktion 'analogRead()' gibt einen Wert zwischen 0 und 1023 zurück.
  // Das liegt daran, dass der ADC (Analog-Digital-Converter) der Arduino
  // eine Auflösung von 10 bit, also 2^10 = 1024 möglichen Werten hat.
  // Die Funktion 'map' bildet den Wert zwischen 0 und 1023 linear
  // auf einen Wert zwischen 100 und 1000 ab
  int frequenz = map (analogRead(POTI), 0, 1023, 100, 1000);
  
  int distanz = messeDistanz();

  // Sendet die Distanz z.B. folgendermaßen zum Laptop: 'Distanz: 10 cm.'
  Serial.print("Distanz = "); // .print() sendet Daten ohne Zeilenumbruch am Ende
  Serial.print(distanz);      // Sendet den Wert der Variable, also die berechnete Distanz
  Serial.println(" cm.");     // .println() sendet die Daten mit Zeilenumbruch am Ende

  if (distanz < 10) {
    // Red LED is on, all other LEDs are off
    digitalWrite (LED_GRUEN, LOW);
    digitalWrite (LED_GELB, LOW);
    digitalWrite (LED_ROT, HIGH);
    Serial.print("Summer ist an. Rote LED ist an.");
    tone(SUMMER, frequenz); // Summer ist an
  } else if ((distanz >= 10) && (distanz < 50)) {
    // Yellow LED is on, all other LEDs are off
    digitalWrite (LED_GRUEN, LOW);
    digitalWrite (LED_GELB, HIGH);
    digitalWrite (LED_ROT, LOW);
    Serial.print ("Summer ist aus. Gelbe LED ist an.");
    noTone(SUMMER);
  } else {
    // Green LED is on, all other LEDs are off
    digitalWrite (LED_GRUEN, HIGH);
    digitalWrite (LED_GELB, LOW);
    digitalWrite (LED_ROT, LOW);
    Serial.print("Summer ist aus. Gruene LED ist an.");
    noTone(SUMMER);
  }

  Serial.print(" Frequenz betraegt ");
  Serial.print(frequenz);
  Serial.println(" Hz.");
  delay(100);
}
```

### Schaltkreis:
[![Schaltkreis für Schritt 10](Images/step10_wiring_diagram.png)](Images/step10_wiring_diagram.png)

### Tipps zur Fehlerbehebung:
* ...

### Nächster Schritt: [Schritt 11 - LCD Display](Schritt-11---Nutze-ein-LCD-Display)