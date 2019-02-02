Die einzige Komponente, die jetzt noch fehlt ist der Temperatur- und Luftfeuchtigkeitssensor.
Der Sensor nutzt nur einen einzigen Pin, um mit dem Arduino zu kommunizieren.
Dieser wird abwechselnd als Input (Arduino sendet Befehle zum Sensor) und Output (Sensor überträgt Ergebnisse an den Arduino) genutzt. 

### Folge der Schritten:

1. Behalte deinen bisherigen Schaltkreis bei!
1. Importiere zwei neue Libraries (wie bei der Display Library zuvor):
   * [https://github.com/adafruit/DHT-sensor-library](https://github.com/adafruit/DHT-sensor-library/archive/master.zip)
   * [https://github.com/adafruit/Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor/archive/master.zip)
1. Verbinde den DHT11 Sensor folgendermaßen:
   * Der linke Pin am Sensor (mit “S” markiert) wird mit Pin 12 am Arduino verbunden
   * Der mittlere Pin am Sensor wird mit +5V am Arduino verbunden
   * Der rechte Pin am Sensor wird mit GND am Arduino verbunden
1. Erstelle ein neues Programm mit dem Code unten und lade es auf den Arduino
   * Damit kannst du testen, ob der Sensor funktioniert.


### Der Code:

```C++
// Die Bibliothek für den DHT11 Sensor
#include "DHT.h"

// Dieser #define Befehl wird dazu benötigt, der Library mitzuteilen,
// welcher Sensortyp genutzt wird (DHT11 in unserem Fall)
#define DHTTYPE DHT11

// Die Datenverbindung zum DHT11 Sensor ist an Pin 12 am Arduino
const int TEMP_SENSOR = 12;

int temperatur = 0;          // In Grad Celcius
int luftfeuchtigkeit = 0;             // In % Luftfeuchtigkeit

// Inititalisiert die Bibliothek, die mit dem Sensor kommuniziert
DHT dht(TEMP_SENSOR, DHTTYPE);

void setup() {
  // Beachte: Der Pin TEMP_SENSOR wird hier nicht explizit initialisiert
  // Dies wird im Hintergrund von der Library übernommen

  // Initialisiert die Library, damit eine Verbindung zum Sensor hergestellt wird.
  // Mehr infos: https://learn.adafruit.com/dht/connecting-to-a-dhtxx-sensor
  // Schau dir z.B. auch das Programm Datei->Beispiele->DHT sensor library an
  dht.begin();

  Serial.begin(115200);
}

void uebertrageWerte() {
  Serial.println("--- Gemessene Werte ---");
  Serial.print("Zeit: ");
  Serial.print(millis());
  Serial.println(" ms seit dem Start.");
  Serial.print("Temperatur: ");
  Serial.print(temperature);
  Serial.println(" °C.");
  Serial.print("Luftfeuchtigkeit: ");
  Serial.print(luftfeuchtigkeit);
  Serial.println(" %.");
  Serial.println();
}

void loop() {
  // Liest die Luftfeuchtigkeit
  luftfeuchtigkeit = (int) dht.readHumidity();

  // Liest die Temperatur
  temperatur = (int) dht.readTemperature();

  // Send values to the laptop for debugging purpose
  uebertrageWerte();

  delay(2000);

  return;
}
```

### Schaltkreis:
[![Wiring diagram step 13](Images/step13_wiring_diagram.png)](Images/step13_wiring_diagram.png)

### Tipps zur Fehlerbehebung
* Die Pins können eine andere Reihenfolge haben, wenn man nur den DHT11 Sensor ohne Breakout-Board (Die kleine Platine, auf dem sich der Sensor befindet) hat.

### Nächster Schritt: [Schritt 14 - Das komplette Projekt](Schritt-14---Das-komplette-Projekt)