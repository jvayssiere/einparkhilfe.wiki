
### Folge den Schritten:

1. Du kannst deinen bisherigen Schaltkreis beibehalten.
1. Füge den Ultraschallsensor folgendermaßen hinzu:
    * `GND` am Sensor mit einem der `GND` Pins am Arduino verbinden
    * `Vcc` am Sensor mit `+5V` am Arduino verbinden
    * `Trig` am Sensor mit `Pin 11` am Arduino verbinden
    * `Echo` am Sensor mit `Pin 10` am Arduino verbinden

Erstelle nun ein neues Programm (und speichere es unter einem anderen Namen):  

1. In der `setup()` Funktion
    * Soll Pin 10 als `INPUT` und Pin 11 als `OUTPUT` initialisiert werden 
    * Eine Serielle Verbindung zum Laptop hergestellt werden.
    * Pin 11 soll auf `LOW` geschaltet werden.
1.  In der `loop()` Funktion
    * Schalte Pin 11 für 15 Mikrosekunden auf `HIGH` (Tipp: nutze die Funktion `delayMicroseconds()`).
    * Der Sensor "antwortet" mit einem Stromimpuls. Lese die Länge diese Impulses mit der Funktion `pulseIn()`
        * Die Dokumentation für `pulseIn()` findest du unter https://www.arduino.cc/reference/en/language/functions/advanced-io/pulsein/
    * Teile die gemessene Länge des Impulses durch 58, um den Abstand in cm zu errechnen.
    
#### Hintergrundwissen: Wo kommt die Zahl 58 her?

Schall breitet sich bei 20°C mit ca. 343 m/s aus,
was umgerechnet bedeutet, dass der Schall ca. 29 Mikrosekunden braucht,
um einen Centimeter zurückzulegen.
Da der Ultraschallsensor (in Mikrosekunden) misst,
wie lange der Schall vom Sensor zu einem Gegenstand und zurück braucht,
muss man die gemessene Zeit noch einmal durch 2 teilen,
um die einfache Distanz zu erhalten.

### Der Code: 
```C++
const int ECHO = 10;
const int TRIGGER = 11;

void setup() {
  pinMode (TRIGGER, OUTPUT);       // Mit diesem Pin wird eine Distanzmessung mit dem Ulstraschallsensor angestoßen
  pinMode (ECHO, INPUT);           // Mit diesem Pin wird eine mit dem Ultraschallsensor gemessene Distanz ausgelesen 

  digitalWrite (TRIGGER, LOW);     // Trigger wird auf LOW geschaltet

  Serial.begin(115200);
}

void loop() {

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

  // Sendet die Distanz z.B. folgendermaßen zum Laptop: 'Distanz: 10 cm.'
  Serial.print("Distanz = "); // .print() sendet Daten ohne Zeilenumbruch am Ende
  Serial.print(distanz);      // Sendet den Wert der Variable, also die berechnete Distanz
  Serial.println(" cm.");     // .println() sendet die Daten mit Zeilenumbruch am Ende

  delay(2000);
}
```

### Schaltkreis:
[![Schaltkreis für Schritt 7](Images/step7_wiring_diagram.png)](Images/step7_wiring_diagram.png)


### Tipps zur Fehlerbehebung:
* Sind `Trigger` und `Echo` richtig angeschlossen (nicht vertauscht)? 

### Nächster Schritt: [Schritt 8 - Funktion ertstellen](Schritt-8---Erstelle-eine-Funktion)
