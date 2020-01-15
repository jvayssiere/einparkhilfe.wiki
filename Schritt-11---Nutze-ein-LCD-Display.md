In diesem Schritt fügen wir nun ein LCD Display zu unserem Schaltkreis hinzu,
damit wir die gemessenen Werte auch ohne angeschlossenen Laptop ausgeben können.

### Folge den Schritten:

1. Füge das LCD Display zu deinem Schaltkreis hinzu
   * `Vcc` am LCD Display -> `+5V` am Arduino
   * `GND` am LCD Display -> `GND` am Arduino
   * `SDA` am LCD Display -> `A4` am Arduino
   * `SCL` am LCD Display -> `A5` am Arduino
1. Lade [die Zip Datei für die benötigte Bibliothek](https://github.com/fdebrabander/Arduino-LiquidCrystal-I2C-library/archive/master.zip) herunter.
1. Wähle im Menü `Sketch` -> `Library importieren` -> `Add Library` und wähle die Datei aus, die du gerade heruntergeladen hast.
1. Im Menü `Datei` -> `Beispiele` sollte nun ein neuer Ordner mit Beispielen für das LCD Display erschienen sein. Die Beispiele von eingebundenen Bibliotheken findest du **ganz unten** im Beispielmenü. Nutze den kleinen Pfeil am unteren Ende des Menüs, um zu scrollen.
    * Mit dem Beispiel `Arduino-LiquidCrystal-I2C-Library` -> `HelloWorld` kannst du testen, ob das Display funktioniert.
    * Öffne das Beispiel einfach und lade es auf den Arduino.
1. Schau dir das Programm an und versuche zu verstehen, wie die Nutzung des LCD Displays funktioniert.
    * Beachte die `include` Befehle am Anfang des Programms, die die benötigten Bibliotheken laden.
    * `LiquidCrystal_I2C.h` ist die Bibliothek, die du gerade importiert hast
    * `Wire ` ist bereits vorinstalliert.
1. Ändere dein Programm so, dass die mit dem Ultraschallsensor gemessene Distanz auf dem LCD Display angezeigt wird.

### Der Code:
```C++
// Die Bibliothek für die I2C Kommunikation zwischen Arduino und LCD Display
#include <Wire.h>

// Die Bibliothek, die das LCD Display ansteuert
#include <LiquidCrystal_I2C.h>

// Initilisiert die Bibliothek
// Beim Arduino Uno wird SCL mit Pin A5, SDA mit Pin A4 verbunden
LiquidCrystal_I2C lcd(0x27, 16, 2);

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

  // Pin, mit dem der Summer verbunden ist
  pinMode (SUMMER, OUTPUT);
  // Deaktiviert den Summer am Anfang
  noTone(SUMMER);
  
  // Analoger Eingang, der die Spannung des Potentiometers ausließt
  pinMode (POTI, INPUT);
  
  // Initialisiert das LCD Display
  lcd.begin();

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
  
  // Schreibt auf das LCD Display
  lcd.clear();
  lcd.setCursor (0, 0);
  lcd.print("Distanz:     cm");
  lcd.setCursor(9, 0);
  lcd.print(distanz);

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
[![Schaltkreis für Schritt 11](Images/step11_wiring_diagram.png)](Images/step11_wiring_diagram.png)

### Tipps zur Fehlerbehebung:
* Falls man auf dem Display nichts erkennen sollte, kann ein zu niedriger Kontrast des Displays dafür Schuld sein.
Den Kontrast kannst du mit einem kleinen Schraubenzieher an dem Potentiometer auf der Rückseite des Displays einstellen.

### Nächster Schritt: [Schritt 12 - Interrupts](Schritt-12---Druckknopf-und-Interrupts)