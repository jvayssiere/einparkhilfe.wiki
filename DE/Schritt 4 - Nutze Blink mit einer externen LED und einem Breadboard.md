Jetzt nutzen wir das erste Mal ein Breadboard,
um exterene Komponenten an den Arduino anzuschließen


### Folge den Schritten:

1. Speichere das in Schritt 2 modifizierte Blink Programm mit einem anderen Namen. z.B. `MeinBlink`
1. Ändere das Programm (an drei Stellen) damit es Pin `9` statt `LED_BUILTIN` nutzt.
    * Du kannst `LED_BUILTIN` direkt mit der Zahl `9` ersetzten. 
1. Nutze ein Breadboard, um eine rote LED und einen 220 Ohm Widerstand an Pin 9 anzuschließen. Schau dir dazu den Schaltplan unten an.
   * Der Widerstand limitiert den elektrischen Strom, der durch die LED fließt. Ohne den Widerstand, würde die LED schnell durchbrennen. 
   * Die Farbringe des 220 Ohm Widerstands sind Rot-Rot-Schwarz-Schwarz-Braun.
   * Ein Bein der LED ist länger als das andere. Das längere Bein wird direkt mit dem Arduino verbunden, das kürzere mit dem Widerstand.  
1. Lade das Programm auf den Arduino.
    * Die LED auf dem Breadbord sollte nun blinken. 
1. Du kannst auch eine Variable für Pin 9 erstellen und diese nutzen
    * So musst du das Programm nur an einer Stelle ändern, wenn du einen anderen Pin als Ausgang für die LED wählen würdest.
    * Schau dir dazu den Beispielcode an


### Der Code: 
```C++
// Mit 'int' deklarierst du eine 'ganzzahlige' Variable.
int pinMitLED = 9; // Hier wird der Variable der Wert 9 zugewiesen (der Pin unserer LED)

void setup() {
  // Der Pin mit der LED wird als Ausgang initialisiert.
  pinMode(pinMitLED, OUTPUT);
}

// Die Loop funktion läuft wieder und wieder in einer Endlosschleife
void loop() {
  digitalWrite(pinMitLED, HIGH);   // Schalte die LED an
  delay(100);                      // Warte 0.1 Sekunden
  digitalWrite(pinMitLED, LOW);    // Schalte die LED aus
  delay(200);                      // Warte 0.2 Sekunden
}
```

### Schaltkreis:
[![Schaltkreis für Schritt 4](Images/step4_wiring_diagram.png)](Images/step4_wiring_diagram.png)

### Tipps zur Fehlerbehebung
* Ist das längere Bein der LED mit dem Ausgang (Pin 9) des Arduino verbunden?

### Nächster Schritt: [Schritt 5 - Ampel](Schritt-5---Erstelle-ein-Ampel-Programm)
