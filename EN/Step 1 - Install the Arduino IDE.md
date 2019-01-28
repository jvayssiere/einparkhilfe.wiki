When we say "Arduino", we mean two things: hardware and software.


[![Arduino Tool Chain](Images/arduino_toolchain.jpg)](Images/arduino_toolchain.jpg)


*TBD: Add a photo showing the laptop with the Arduino IDE full screen, the USB cable, the Arduino Uno and the breadboard*

The **hardware** part is the board, such as for example the [Arduino Uno](https://store.arduino.cc/arduino-uno-rev3) board, which contains a microcontroller and some additional circuitry for supplying power to the microcontroller and for allowing the microcontroller to communicate with the laptop over the USB cable. A microcontroller is a microchip which contains everything you need for running your own programs. You can think of the microcontroller as a very small, very cheap and very underpowered tiny computer.

In the case of the [Arduino Uno](https://store.arduino.cc/arduino-uno-rev3) which we are using in this tutorial, the microcontroller is a [Atmel ATmega 328P](https://en.wikipedia.org/wiki/ATmega328) which contains: 
* 32 KB of flash memory for storing your programs.
* 2KB of RAM for storing temporary program data while the program is executing
* Various inputs and outputs ports for communicating with external electronic components

The **software** part is the Arduino IDE (Integrated Development Environment). This is an application that runs on your laptop and where you will prepare your Arduino programs before uploading them to the Arduino board. It is also in this application that you will see data sent to the laptop from the Arduino while your Arduino program is running. As a matter of fact, sending messages from the Arduino board to your laptop over USB is about the only way to debug an Arduino program while it is running.

**Here's what to do:**

1. Go to [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)
1. Under “Download the Arduino IDE”, choose the version that matches your operating system and download it.
1. Follow the installation instructions.

**Troubleshooting tips:**
* Make sure you are administrator on your laptop before installing the IDE. If you are on Windows and cannot be administrator, note that there is a special ZIP file for installing the Arduino for non-administrators at the URL listed above.

**Next Step:** [Step 2 - Upload "Blink"](Step-2---Open-and-upload-the-"Blink"-Arduino-program)