Let's now upload our first program from the laptop to the Arduino board in order to check that the Arduino IDE works as it should. We assume here that you are using a Arduino Uno board.

**Here's what to do:**

1. Plug your Arduino board into one of the USB ports of your laptop
1. Start the Arduino IDE
1. In the Arduino IDE, in menu "Tools", choose "Board" and make sure that "Arduino/Genuino Uno" is selected. 
1. In menu “Tools”, choose “Port” then select the item with a name that contains “Arduino/Genuino Uno”.
1. In menu “File”, choose “Examples” -> “01.Basics” -> “Blink”. This will open a window that shows you the source code of the “Blink” example program.
1. In this new window, click on the icon with the arrow pointing to the right. This will compile the program and upload it to the Arduino board. The program on the Arduino board starts automatically as soon as it is uploaded.
1. The on-board LED should blink one second off, one second off. This is the LED with the letter "L" printed next to it. It is located not too far from port 13. 

**Troubleshooting tips:**

* Is the port the right one?
* Is the board type the right one?
* Is the USB cable plugged in?
* Are you using a good USB cable and not a "charge only" USB cable that only provides power and cannot transmit data?

**Next Step:** [Step 3 - Modify “Blink”](Step-3---Modify-the-“Blink”-Arduino-program)