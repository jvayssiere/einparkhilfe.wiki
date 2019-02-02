Jetzt werfen wir einen ersten Blick auf den Programmcode des Blink Beispiels,
ändern es ein wenig und laden es wieder auf den Arduino.

### Folge den Schritten:

1. Modifiziere den Code des Blink Beispiels so, dass die LED schnelle blinkt.
1. Beachte die Aufrufe der Funktion `delay()` in der `loop()` Funktion:
    * Die `loop()` Funktion wird auf dem Arduino in einer Endlosschliefe ausgeführt 
    * `delay()` verzögert die Ausführung des Programms um den übergenen Parameter in Millisekunden 
1. Lade das Programm wieder auf den Arduino und achte auf die LED.


### Der Code: 
```C++
void setup() {
  // Der Pin LED_BUILTIN wird als Ausgang initialisiert.
  pinMode(LED_BUILTIN, OUTPUT);
}

// Die Loop funktion läuft wieder und wieder in einer Endlosschleife 
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // Schalte die LED an (HIGH ist das Spannunglevel; hier 5V)
  delay(100);			     // Warte 0.1 Sekunden
  digitalWrite(LED_BUILTIN, LOW);    // Schalte die LED aus, indem die Spannung auf LOW (0V) gesetzt wird
  delay(200);                        // Warte 0.2 Sekunden
}
```

### Tipps zur Fehlerbehebung:
* Hast du das Programm nach den Modifikationen wieder auf den Arduino geladen?
* Wurde der Upload auf den Arduino erfolgreich beendet?

### Nächster Schritt [Schritt 4 - Externe LED](Schritt-4---Nutze-Blink-mit-einer-externen-LED-und-einem-Breadboard)
