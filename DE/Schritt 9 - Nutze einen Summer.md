In diesem Schritt fügen wir einen Summer hinzu, der immer dann einen Ton macht, wenn die rote LED an ist.

### Folge den Schritten:

1. Füge eine passiven Summer zu deinem Schaltkreis hinzu und verbinde ihn mit Pin 7 am Arduino
    * Auf der Oberseite des Summers ist das Bein, das mit Pin 7 verbunden wird, meist mit einem `+` gekennzeichnet.
1. Deklariere Pin 7 in der `setup()` Funktion als `OUTPUT`
1. Lasse den Summer in der `loop()` Funktion mit 440 Hz piepsen, wenn die rote LED an ist.
    * Das kannst du mit den Funktionen [`tone()`](https://www.arduino.cc/reference/en/language/functions/advanced-io/tone/) und [`noTone()`](https://www.arduino.cc/reference/en/language/functions/advanced-io/notone/) machen.

### Der Code:
```C++
const int LED_GRUEN = 5;
const int LED_GELB = 6;
const int LED_ROT = 9;

const int ECHO = 10;
const int TRIGGER = 11;

const int SUMMER = 7;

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

  // Initialisieren der Seriellen Verbindung zum Laptop
  Serial.begin(115200);
}

// Diese Funktion misst die Distanz mit Hilfe des Ultraschallsensors
// und gibt sie als 'int' (Ganzzahl) zurück.

// Die Deklaration der Funktion mit 'int messeDistanz() { ... }' drückt aus,
// dass diese Funktion einen Wert vom Typ int (eine Ganzzahl) zurück gibt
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
    Serial.println ("Summer ist an. Rote LED ist an.");
    tone(SUMMER, 440); // Summer ist an
  } else if ((distanz >= 10) && (distanz < 50)) {
    // Yellow LED is on, all other LEDs are off
    digitalWrite (LED_GRUEN, LOW);
    digitalWrite (LED_GELB, HIGH);
    digitalWrite (LED_ROT, LOW);
    Serial.println ("Summer ist aus. Gelbe LED ist an.");
    noTone(SUMMER);
  } else {
    // Green LED is on, all other LEDs are off
    digitalWrite (LED_GRUEN, HIGH);
    digitalWrite (LED_GELB, LOW);
    digitalWrite (LED_ROT, LOW);
    Serial.println ("Summer ist aus. Gruene LED ist an.");
    noTone(SUMMER);
  }

  delay(500);
}
```

### Schaltkreis:
[![Schaltkreis für Schritt 9](Images/step9_wiring_diagram.png)](Images/step9_wiring_diagram.png)

### Tipps zur Fehlebehebung
* Ist der Summer richtig herum angeschlossen?
Achte darauf, welche Seite mit GND und welche mit dem Ausgangspin am Arduino verbunden ist.

### Nächster Schritt: [Schritt 10 - Potentiometer](Schritt-10---Nutze-ein-Potentiometer)
