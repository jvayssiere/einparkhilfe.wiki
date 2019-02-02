In diesem Schritt lernst du, wie du Informationen zum Laptop senden kannst. 
Das wird dir später helfen, deine Programme zu "debuggen", also Fehler zu finden.

### Folge den Schritten:

1. Modifiziere das Programm aus Schritt 5:
   * Initialisiere die serielle Verbindung (das ist hier die Verbindung vom Arduino zum Laptop per USB Kabel) in der `setup()` Funktion  
   * Sende den Namen der aktuellen Farbe (“ROT”, “GELD” or “GRUEN”) bei jeder Änderung der Ampel in der `loop()` Funktion.  
   * Schau dir das Beispiel `DigitalReadSerial` aus dem Menü `Datei` -> `Beispiele` -> `01.Basics` an.
   * Hier kannst du abschauen, wie die Serielle Verbindung intialisiert und genutzt wird.
1. Lade dein verändertes Programm wieder auf den Arduino.  
1. Öffne den Seriellen Monitor unter `Tools` -> `Serial Monitor`
1. Wähle im Seriellen Monitor die gleiche Übertragungs-Geschwinidigkeit, die du bei der Initialisierung der Seriellen Verbindung in der `setup()` Funktion angegeben hast
    * Im Beispiel unten beträgt diese `115200`

### Der Code:
```C++
const int LED_GRUEN = 5;
const int LED_GELB = 6;
const int LED_ROT = 9;

void setup() {
  pinMode (LED_GRUEN, OUTPUT);
  pinMode (LED_GELB, OUTPUT);
  pinMode (LED_ROT, OUTPUT);
  
  Serial.begin(115200); // Initialisiert die Serielle Verbindung
}

void loop() {
  // Die rote LED ist an, alle anderen sind aus.
  digitalWrite (LED_GRUEN, LOW);
  digitalWrite (LED_GELB, LOW);
  digitalWrite (LED_ROT, HIGH);
  Serial.println("ROT"); // Sendet eine Zeile über die Serielle Verbindung
  delay (1000);

  // Die gelbe LED ist an, alle anderen sind aus.
  digitalWrite (LED_GRUEN, LOW);
  digitalWrite (LED_GELB, HIGH);
  digitalWrite (LED_ROT, LOW);
  Serial.println("GELB"); // Sendet eine Zeile über die Serielle Verbindung
  delay (1000);

  // Die grüne LED ist an, alle anderen sind aus.
  digitalWrite (LED_GRUEN, HIGH);
  digitalWrite (LED_GELB, LOW);
  digitalWrite (LED_ROT, LOW);
  Serial.println("GRUEN"); // Sendet eine Zeile über die Serielle Verbindung
  delay (1000);
}
```

### Schaltplan:
Bleibt gleich zu Schritt 5.


### Tipps zur Fehlerbehebung:
* Stelle sicher, dass du in `Seriel.begin()` und im Seriellen Monitor die gleiche Geschwindigkeit eingestellt hast.


### Nächster Schritt: [Schritt 7 - Ultraschallsensor](Schritt-7---Nutze-den-Ultraschallsensor)
