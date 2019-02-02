Jetzt können wir das Programm aus Schritt 4 erweitern und eine Ampel bauen.

### Folge den Schritten:

1. Verbinde - wie im vorigen Schritt bei der roten LED - die gelbe LED mit Pin 6 und die grüne an Pin 5
1. Verändere das Programm so, dass die LEDs wie bei einer Ampel abwechselnd leuchten.
    * Füge mehr `delay()` und `digitalWrite()` Kommandos in der `loop()` Funktion hinzu
    * Schalte z.B. jeweils eine LED an, während die anderen ausgeschaltet sind. 

Tipp: Erstelle Konstanten, z.B. LED_ROT, LED_GELB und LED_GRUEN, um einen besseren Überblick über die Pins mit den LEDs zu behalten.

### Der Code:
```C++
// 'const' drückt aus, dass sich der Wert der Variable beim Ausführen des Programms nicht ändern wird.
const int LED_GRUEN = 5;
const int LED_GELB = 6;
const int LED_ROT = 9;

void setup() {
  pinMode (LED_GRUEN, OUTPUT);
  pinMode (LED_GELB, OUTPUT);
  pinMode (LED_ROT, OUTPUT);
}

void loop() {
  // Die rote LED ist an, alle anderen sind aus.
  digitalWrite (LED_GRUEN, LOW);
  digitalWrite (LED_GELB, LOW);
  digitalWrite (LED_ROT, HIGH);
  delay (1000);

  // Die gelbe LED ist an, alle anderen sind aus.
  digitalWrite (LED_GRUEN, LOW);
  digitalWrite (LED_GELB, HIGH);
  digitalWrite (LED_ROT, LOW);
  delay (1000);

  // Die grüne LED ist an, alle anderen sind aus.
  digitalWrite (LED_GRUEN, HIGH);
  digitalWrite (LED_GELB, LOW);
  digitalWrite (LED_ROT, LOW);
  delay (1000);
}
```

### Schaltplan:
[![Schaltflan für Schritt 5](Images/step5_wiring_diagram.png)](Images/step5_wiring_diagram.png)

### Tipps zur Fehlerbehebung:
* Sind alle LEDs richtig angeschlossen (langes Bein/kurzes Bein)
* Sind alle LEDs mit GND verbunden?
    * An manchen Breadboards ist die Querreihe für die Verbindung mit GND in der Mitte unterbrochen.

### Nächster Schritt: [Schritt 6 - Serial](Schritt-6---Sende-Informationen-zum-Laptop)

