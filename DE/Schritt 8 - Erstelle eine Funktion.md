In diesem Schritt verbinden wir nun die einzelnen Teile aus den vorigen Schritten.
Den Ultraschallsensor und das Programm, das wir zum auslesen genutzt haben. Und die LEDs mit dem Programm, dass die Ampelsteuerung simuliert hat. 

Alles was wir dazu brauchen sind ein paar Zeilen neuer Programmcode.
Und damit der Code strukturierter und verständlicher bleibt,
erstellen wir in diesem Schritt eine Funktion, die alles enthält,
was wir zum messen mit dem Ultraschallsensor und berechnen der Distanz enthält.

In der `loop()` Funktion können wir diese Funktion dann aufrufen,
wenn eine Distanzmessung benötigt wird. 


### Folge den Schritten:

1. Du kannst deinen bisherigen Schaltkreis beibehalten.
1. Erstelle eine Funktion mit dem Namen `messeDistanz()` 
Das eine Messung mit dem Ultraschallsensor anstößt
und die berechnete Distanz in cm zurück gibt
1. Nutze diese Funktion zusammen mit dem Code für die Ampel, und
   * schalte die rote LED an, wenn die Distanz kleiner als 10cm ist
   * schalte die gelbe LED an, wenn die Distanz zwischen 10 und 50cm liegt
   * schalte die grüne LED an, wenn die Distanz größer als 50cm ist


### Der Code:
```C++
const int LED_GRUEN = 5;
const int LED_GELB = 6;
const int LED_ROT = 9;

const int ECHO = 10;
const int TRIGGER = 11;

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
    Serial.print ("ROT");
  } else if ((distanz >= 10) && (distanz < 50)) {
    // Yellow LED is on, all other LEDs are off
    digitalWrite (LED_GRUEN, LOW);
    digitalWrite (LED_GELB, HIGH);
    digitalWrite (LED_ROT, LOW);
    Serial.print ("GELB");
  } else {
    // Green LED is on, all other LEDs are off
    digitalWrite (LED_GRUEN, HIGH);
    digitalWrite (LED_GELB, LOW);
    digitalWrite (LED_ROT, LOW);
    Serial.print ("GRUEN");
  }
  Serial.println(" ist an.");

  delay(500);
}
```

### Schaltkreis:
Bleibt gleich zu Schritt 7.


### Tipps zur Fehlerbehebung:
* ...

### Nächster Schritt: [Schritt 9 - Summer](Schritt-9---Nutze-einen-Summer)