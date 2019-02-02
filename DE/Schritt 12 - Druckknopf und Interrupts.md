Interrupts sind sehr mächtige "Werkzeuge", um ein Programm auf bestimmte Ereignisse reagieren zu lassen.
Es gibt sogar Arduino Programme, die komplett auf Interrupts basieren und eine leere `loop()` Funktion haben.

In diesem Schritt fügen wir einen Druckknopf hinzu. Wenn der Knopf gedrückt wird, wird eine Boolsche Variable (eine Variable mit genau zwei Zuständen: `true`/`false`) geändert.
War die Variable auf `false` wird sie zu `true` geändert und umgekehrt. 

Mit dieser Variable wird dann später entschieden, ob der Ton an oder aus sein soll.

Folge den Schritten:

1. Füge einen Druckknopf zu deinem Schaltkrei hinzu und verbinde ihn mit Pin 2.
   * Schau dir auf dem Schaltplan unten genau an, wie du den Knopf platzieren musst
   * Es ist wichtig, dass er über den Spalt in der Mitte des Breadboards gesteckt wird
   * Ein Bein des Knopfs wird mit Pin 2 am Arduino verbunden.
   * Das andere Bein mit GND.
1. Deklariere Pin 2 als `INPUT_PULLUP` in der `setup()` Funktion. [Dokumentation zu INPUT_PULLUP](https://www.arduino.cc/en/Tutorial/DigitalPins).
1. Erstelle eine Funktion mit dem Namen `knopfGedrueckt()` und registriere einen Interrupt an Pin 2 für diese Funktion. [Dokumentation zu interrupts](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/)
1. Erstelle eine globale Boolean Variable **in einem neuen Programm**, deren Wert jedes Mal in der `knopfGedrueckt()` Funktion geändert wird. 
1. Schalte alle drei LEDs in der `loop()` Funktion an, wenn die Variable `true` ist und aus, wenn ihr Wert `false` ist.
1. Sende in der `loop()` Funktion auch noch den Status der Variable über die Serielle Verbindung an den Laptop.



### Der Code:

**Beachte**: Der Code in diesem Beispiel ist nur dafür gedacht, die Funktionsweise von Interrupts zu erklären und nutzt nur einen Teil der bisherigen Komponenten.
Behalte deinen Schaltkreis und dein bisheriges Programm bei!

```C++
const int KNOPF = 2;
const int LED_GRUEN = 5;
const int LED_GELB = 6;
const int LED_ROT = 9;

boolean tonAn = true;     // Ton ist am Anfang an

// Diese Funktion wird jedes Mal aufgerufen, wenn der Knopf gedrückt wird
void knopfGedrueckt() {
  // "!" ist die logische Negierung
  // so wird TRUE zu FALSE und FALSE zu TRUE
  tonAn = !tonAn;
}

void setup() {

  // Liest man den Pin mit digitalRead() aus
  // hat er den Wert HIGH, solange der Knopf nicht gedrückt ist.
  pinMode (KNOPF, INPUT_PULLUP);

  pinMode (LED_GRUEN, OUTPUT);          // The pin the green LED is connected to
  pinMode (LED_GELB, OUTPUT);         // Same for the yellow LED...
  pinMode (LED_ROT, OUTPUT);            // ... and for the red LED.

  // Registriert einen Interrupt für den Knopf: Die Funktion knopfGedrueckt()
  // wird jedes Mal aufgerufen, wenn die Spannung am Pin des Duckknopfs
  // von HIGH zu LOW fällt, er also gedrückt wird.
  // (deshalb wird hier der Interrupt Modus FALLING verwendet)
  // Die Interrupt Funktion wird - egal wo die Ausführung des Programmes gerade ist - direkt aufgerufen
  attachInterrupt(digitalPinToInterrupt(KNOPF), knopfGedrueckt, FALLING);

  Serial.begin(115200);
}

void loop() {

  // Sende den Status der Variable an den Laptop
  Serial.print("Ton ist: ");
  if (tonAn) {
    Serial.println("AN");
  } else {
    Serial.println("AUS");
  }

  // Aktualisiere die LEDs
  digitalWrite(LED_GRUEN, tonAn);
  digitalWrite(LED_GELB, tonAn);
  digitalWrite(LED_ROT, tonAn);

  delay(100);

  return;
}
```

### Schaltkreis:
[![Wiring diagram step 12](Images/step12_wiring_diagram.png)](Images/step12_wiring_diagram.png)

**Tips zur Fehlerbehebung:**
* Wenn beim Kompilieren die Fehlermeldung `‘digitalPinToInterrupt’ was not declared in this scope` auftritt, kann man versuchen
    * statt `attachInterrupt(digitalPinToInterrupt(KNOPF), knopfGedrueckt, FALLING);`
    * direkt `attachInterrupt(KNOPF, knopfGedrueckt, FALLING);` zu nutzen

### Nächster Schritt: [Schritt 13 - DHT11 Sensor](Schritt-13---Temperatur-und-Luftfeuchtigkeitssensor)