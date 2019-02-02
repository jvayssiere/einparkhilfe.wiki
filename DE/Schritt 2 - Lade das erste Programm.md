Jetzt kannst du das erste Programm auf den Arduino laden,
um zu testen, ob die Arduino IDE und die Verbindung zu deinem Arduino
Board richtig funktionieren. Wir gehen dabei davon aus, dass du einen Arduino Uno nutzt.

### Folge den Schritten:

1. Starte die Arduino IDE
1. Schließe den Arduino Uno per USB Kabel an einen USB Anschluss deines Laptops
1. Wähle in der Arduino IDE das Menü `Tools`, dann `Board` und wähle `Arduino/Genuino Uno`
1. Wähle im Menü `Tools` -> `Serieller Port` den Eintrag der `Arduino/Genuino Uno` enthält.
1. Wähle im Menü `Datei` -> `Beispiele` -> `01.Basics` -> `Blink`. 
    * Es sollte sich ein Fenster mit dem Programmcode des "Blink" Programms öffnen
1. Klicke in diesem Fenster auf die Schaltfläche mit dem `Pfeil nach rechts`.
    * Damit kompilierst du das Programm und lädst es auf den Arduino.
    * Das Programm fängt dort an zu laufen sobald es fertig geladen ist.
1. Eine LED auf dem Arduino sollte jetzt anfangen zu blinken
    * Sie sollte jeweils im Wechsel eine Sekunde an und dann wieder aus bleiben.
    * Die LED ist mit dem Buchstaben "L" markiert, in der Nähe von Pin 13 

### Tipps zur Fehlerbehebung:
* Hast du den richtigen Board Typ gewählt? Siehe **Punkt 3**.
* Hast du den richtigen Port gewählt? Siehe **Punkt 4**.
* Ist der Arduino per USB an den Laptop angeschlossen?
* Benutzt du ein "gutes" USB Kabel? Manche USB Kabel liefern nur Strom, können aber keine Daten übetragen.

### Nächster Schritt: [Schritt 3 - Modifiziere das "Blink" Programm](Schritt-3---Modifiziere-das-“Blink”-Programm)