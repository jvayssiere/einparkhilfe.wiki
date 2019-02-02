[![](Images/arduino_tutorial_bobby_car_banner.jpg)](Images/arduino_tutorial_bobby_car_banner.jpg)


**Worum geht's?**

This is (yet another) beginner-level Arduino tutorial that takes people from zero to building and understanding a simple "einparkhilfe" system using a ultrasound distance measurement sensor, an Arduino Uno microcontroller board and various other common components.

"Einparkhilfe" is the German word for what is also known as a "reversing radar" or "parking radar", i.e. a system installed in a car for sensing the proximity of other cars and obstacles in order to help the driver reverse-park the car.

**Willst du direkt starten?**

[Beginne mit Schritt 1](Schritt-1---Die-Arduino-IDE-installieren)

**Wie kann ich das Tutorial nutzen?**

Das Tutorial ist für einen ungefähr dreistündingen Kurs ausgelegt, den wir so schon mehrere Male in verschiedenen Makerspaces angeboten haben,
z.B. dem [Makerspace Rhein-Neckar](https://makerspace-rheinneckar.de/) in Ludwigshafen und dem [CoMakingSpace](https://comakingspace.org/) in Heildelberg.

Du solltest der Anleitung aber auch so folgen können, wenn du die in der "Materialliste" aufgeführte Hardware hast.

**Wie ist das Tutorial gegliedert?**

Es gibt 14 Schritte, die du auch rechts im "Content" Menü sehen kannst.

**Beachte: Um das "Content" Menü besser sehen zu können ist es hilfreich, das die "Pages" Schaltfläche einzuklappen**

Die Schritte 1 - 13 stellen jedes einzelne Element unserer "Einparkhile" in einem separaten Beispiel vor.
So kannst du viele Teile der Arduino Programmierung Schritt für Schritt kennenlernen: 
Die Entwicklungsumgebung einrichten, Programme laden, mit dem Laptop kommunizieren, digitale Ein- und Ausgänge, analoge Eingäge, Bibliotheken verwenden, etc.
Schritt 14 bringt dann alles zu einem vollständigen Programm zusammen.

**Wo finde ich den Programmcode?**

Der Programmcode für jeden Schritt kannst du [in diesem Reposittory im Bereich "Code"](https://github.com/jvayssiere/einparkhilfe) finden.

Du kannst den gesamten Code auf einmal herunterladen, wenn du auf der verlinkten Seite den grünen Button "Clone or download" und dann "Download ZIP" wählst.
Der Code ist so strukturiert, dass jeder Ordner das Programm für genau einen Schritt enthält.

**Materialliste**

Das Tutorial basiert auf dem "Arduino Starter Kit" das du [direkt beim Hersteller in China](https://www.aliexpress.com/item/LAFVIN-Super-Starter-Kit-for-Arduino-UNO-R3-with-CD-Tutorial/32865507121.html) oder manchmal bei diversen lokalen Händlern kaufen kannst.

Folgene Hardware brauchst du für das Tutorial:

* Ein Arduino Uno Board (oder ein beliebiger Klon davon).
* Ein gutes USB Kabel (gut heißt, es kann Strom und Daten übertragen. Manche Kabel können nur Strom übertragen, z.B. zum Laden von Handys) 
* Ein paar Steckkabel (männlich-männlich)
* Ein paar Steckkabel (männlich-weiblich)
* Ein Breadboard (830 Pins). Ein kleineres kann auch funktionieren, die Verkabelung wird dann aber etwas chaotischer.
* 3 LEDs, idealerweise rot, gelb und grün
* 3 Widerstände mit 220 Ohm
* Ein [HC-SR04](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) Ultraschallsensor (zur Distanzmessung)
* Ein Summer
* Ein Potentiometer. Mit mindestens 1k Ohm, idealerweise mit größerem Widerstand.
* Ein LCD display (2 Zeilen mit jeweils 16 Zeichen) mit einem I2C Verbindungsboard (Das I2C Board heißt üblicherweise LCM1602).
* Ein Button
* Ein [DHT11](https://www.mouser.com/ds/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf) Temperature / Luftfeuchtigkeitssensor (DHT22 funktioniert auch).

**Fragen stellen und Feedback geben**

* Wenn du Fragen zu dem Code oder Tutorial hast, kannst du ein [Issue](https://github.com/jvayssiere/einparkhilfe/issues) erstellen..
* Wenn du Verbesserungen einbringen oder Fehler im Code beheben möchtest, kannst du einen [Pull Request](https://github.com/jvayssiere/einparkhilfe/pulls) erstellen.

**Wer hat das Tutorial erstellt?**

Das Tutorial wurde von [Julien Vayssière](https://github.com/jvayssiere) und [Daniel Kalbert](https://github.com/dkalbert) erstellt.
Wir möchten allen Workshop-Teilnehmern danken, die mit ihrem Feedback dazu beigetragen haben, das Tutorial besser zu machen!

* [Zurück zur Hauptseite](Home)