Welcome to the "Einparkhilfe" Arduino Tutorial.

**What is this?**
This is (yet another) beginner-level Arduino tutorial that takes people from zero to building and understanding a simple "einparkhilfe" system using a ultrasound distance measurement sensor, an Arduino Uno microcontroller board and various other common components.

"Einparkhilfe" is the German word for what is known as a "reversing radar" or "parking radar", i.e. a system installed in a car for sensing the proximity of other cars and obstacles in order to help the driver reverse-park the car.

** How can I start straight away?**
Jump to [Step 1](Step-1---Install-the-Arduino-IDE)**

**How can it be used?**
We created this tutorial so that it can be taught in about 3 hours in a classroom-style setting. We tried it successfully in different makerspaces such as the [Makerspace Rhein-Neckar](https://makerspace-rheinneckar.de/) and the [CoMakingSpace](https://comakingspace.org/) in Heildelberg.

It should definitely be possible to follow this tutorial online provided you have access to the hardware listed below under "Bill of Material".

**How is the tutorial structured?**
There are 14 steps to the tutorial, see the "Content" sidebar to the right.

**Note: In order to better see the "Content" sidebar, please collapse the "Pages" box in the top-right corner of this page.**

Steps 1 to 13 introduce every single element of our "einparkhilfe" as separate examples. This allows us to touch on most aspects of Arduino programming: setting up the tool chain, uploading programs, communicating with the laptop, digital inputs and outputs, analog inputs, installing libraries, etc. Step 14 puts everything together in one single program.

** Where can I see all the code?**
All the code for every step of this tutorial can be found in the [code section of this repository](https://github.com/jvayssiere/einparkhilfe).

You can download the whole code in one go by clicking the the green button "Clone or download" on the page linked right above and then choosing "Download ZIP". The code is organised using one folder for each Arduino program since this is the folder structure the Arduino IDE expects.

**Bill of Material**
We built this tutorial around a popular "Arduino Starter Kit" which you can [order directly from the manufacturer in China](https://www.aliexpress.com/item/LAFVIN-Super-Starter-Kit-for-Arduino-UNO-R3-with-CD-Tutorial/32865507121.html) or sometimes purchase through a retailer in your own country.

Here's all the hardware you need for this tutorial:

1. One Arduino Uno board, or a clone thereof.
1. One good USB cable (good = can transmit power AND data, as opposed to "charge only" USB cables that can only be used for recharging mobile devices) 
1. A bunch of male-male jumper wires
1. Some male-female jumper wires
1. A full-size breadboard (830 pins). A smaller breadboard may work too but the wiring will be very messy.
1. 3 LEDs, ideally red, yellow and green
1. 3 resistors with a value of 220 Ohm
1. One HC-SR04 ultrasound distance measurement sensor
1. One piezo buzzer
1. One linear potentiometer. Value at least 1k Ohm, ideally more.
1. One LCD display (2 lines of 16 characters each) with a I2C extension board attached at the back (the extension board is knownl as LCM1602).
1. One push button
1. One DHT11 combined temperature / humidity sensor (DHT22 will work too).

**How to ask questions or give feedback**
* If you have a question about either the tutorial or the code, please create an [issue](https://github.com/jvayssiere/einparkhilfe/issues).
* If you would like to suggest an improvement or submit a bug fix to the code, please create a [pull request](https://github.com/jvayssiere/einparkhilfe/pulls).

**Who created this tutorial?**
This tutorial was created by [Julien Vayssière](https://github.com/jvayssiere) and [Daniel Kalbert](https://github.com/dkalbert).

[Back to the main page](Home)