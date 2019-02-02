Der Begriff **Arduino** ist zunächst ein Synonym für zwei Komponenten: **Hardware** und **Software**

*TBD: Add a photo showing the laptop with the Arduino IDE full screen, the USB cable, the Arduino Uno and the breadboard*

Die **Hardware-Komponente** ist zum Beispiel der Arduino Uno - 
eine kleine Platine mit einem Microcontroller und weiteren Schaltkreisen 
(z.B. für die Stromversorgung oder die USB Verbindung zum Computer).
Der Mikrocontroller selbst enthält schon alles, was dein Programm zum Laufen brauchen. 
Man könnte ihn auch als kleinen, günstigen und sehr leistungsschwachen Computer bezeichnen.

Der Mikrocontroller des [Arduino Uno](https://store.arduino.cc/arduino-uno-rev3)
den wir in diesem Tutorial nutzen, ist ein [Atmel ATmega 328P](https://en.wikipedia.org/wiki/ATmega328). Dieser hat: 
* 32 KB Flash-Speicher, um deine Programme zu speichern.
* 2 KB RAM um temporäre Daten währen der Ausführung des Programms zu speichern.
* Verschiedene Ein- und Ausgänge, um mit externen Komponenten zu kommunizieren

Die **Software-Komponente** Ist die Arduino IDE (Integrated Development Environment; deutsch: Integrierte Entwicklungsumgebung).
Mit dieser Anwendung kannst du Programme für den Arduino auf deinem Laptop schreiben und sie auf das Board laden.
Außerdem kannst du damit Daten ansehen, die ein Arduino-Programm - während es läuft - an den Laptop senden.
Das ist besonders hilfreich bei der Fehlerbehebung.

### So kannst du die Arduino IDE installieren: 

1. Öffne [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)
1. Unter “Download the Arduino IDE” musst du die passende Version für dein Betriebssystem wählen.
1. Folge den Installationshinweisen.

### Tipps zur Fehlerbehebung:
* Stelle sicher, dass du für die Installation auch Administrationsrechte auf deinem Laptop hast.
Für Windows Nutzer ohne Administrationsrechte gibt es auf der Downloadseite auch eine .zip Datei mit der Arduino IDE.
* *TBD: Say something about the Web IDE?*

### Nächster Schritt: [Schritt 2 - Lade das erste Programm](Schritt-2---Lade-das-erste-Programm)
