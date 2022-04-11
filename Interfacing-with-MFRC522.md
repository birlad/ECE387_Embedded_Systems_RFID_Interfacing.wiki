**Dhruv Birla\
ECE387 A\
Midterm Project**

# MFRC522 Interfacing
For this project, I interfaced with the MFRC522 (aka RC522) reader. This chip reads RFID/NFC tags, operating at 13.56 MHz frequency. The tags need to be placed in close contact with the reader to be detected. I attempted to find a working C library for using the MFRC522 with an Arduino Uno, or ATMega328P microprocessor to create a sample program that reads the UID of MIFARE Classic S50 Cards and prints the information to an HD44780 16x2 LCD (the library for the LCD was provided by Dr. Peter Jamieson). Unfortunately, there are a lot of "libraries" out there that claim to work but I have not had any success working with them and wasn't able to test some others due to time constraints. Therefore, the sample program I have created contains some pseudocode in the form of comments. In the Resources section, I have provided a list of libraries that may work for this purpose, and a link to a library for Arduino IDE which works perfectly (this might be more useful to use for final projects).

## Hardware
I used the following to interface my MFRC522 reader with an Arduino Uno:
* MFRC522 Reader Module with S50 White Card and Key Ring - [https://www.amazon.com/dp/B07KGBJ9VG?ref=ppx_yo2ov_dt_b_product_details&th=1](https://www.amazon.com/dp/B07KGBJ9VG?ref=ppx_yo2ov_dt_b_product_details&th=1)
    * NOTE: Please use an official MFRC522 reader only as fakes/defects will not work and cause a lot of frustration!
    * Properly soldering the connection pins onto the MFRC522 reader is necessary.
* Arduino Uno R3 - [https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6](https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6) (and a USB 2.0 A-Male to B-Male cord for programming the Arduino)
* Jumper Wires

## Wiring and Diagrams
Below are three images: one that shows the wiring for the MFRC522 in fritzing, one that shows a picture of my wiring for the LCD screen in tinkercad, and one that shows a picture of my setup (I followed the same wire colors as the other diagrams for consistency). Having the exact wiring shown for the MFRC522 is important for it to function correctly on an Arduino Uno - the wiring WILL NEED to be different if using Arduino Mega or a different Arduino board.

I would recommend first trying to run Arduino IDE code after wiring everything up to make sure everything works. You can find the Arduino IDE library at [https://github.com/miguelbalboa/rfid](https://github.com/miguelbalboa/rfid). After installing the library, try running the "DumpInfo" example in the library and compare your output to the output shown in [https://youtu.be/KQiVLEhzzV0?t=205](https://youtu.be/KQiVLEhzzV0?t=205) before proceeding further. For troubleshooting, check [https://github.com/miguelbalboa/rfid#troubleshooting](https://github.com/miguelbalboa/rfid#troubleshooting).

**IMPORTANT:** the MFRC522 uses a 3.3V power source, while the LCD uses a 5.0V source!

MFRC522 Wiring (Note that breadboarding will not work; instead, jumper wires should be attached to soldered pin connectors on the reader):
![image](https://user-images.githubusercontent.com/69487256/162602559-3c7fd2ef-3152-448a-81fd-445761d69265.png)  

LCD Wiring:
![image](https://user-images.githubusercontent.com/69487256/162648249-ac5a4fbe-413b-4af1-8d9f-e11dc2e6afe7.png)  

My setup:  
![image](https://user-images.githubusercontent.com/69487256/162654337-6c876368-01f4-4020-898a-a18bee891741.png)

## Compilation and Usage
To compile and run the library on your machine, you will first need to install the avr-gcc toolchain as per [https://blog.zakkemble.net/avr-gcc-builds/](https://blog.zakkemble.net/avr-gcc-builds/). Next, follow these steps to run the code on your Arduino (note that the comport in step 4 should match the comport that you are using. Check this in Arduino IDE):

1. Use the avr-gcc.exe to create object files
2. Use avr-gcc.exe to create executable files
3. Use avr-objcopy to create hex files
4. Use avrdude.exe to upload the code to the appropriate comport

## Video Demo
[https://youtu.be/Znpc6_p5l1o](https://youtu.be/Znpc6_p5l1o)

## Resources
* Arduino IDE Library: [https://github.com/miguelbalboa/rfid](https://github.com/miguelbalboa/rfid)
    * This library is in C++, so maybe a C++ to C compiler could work - [https://llvm.org/](https://llvm.org/)
* Demo of Arduino IDE library - "DumpInfo" example: [https://youtu.be/KQiVLEhzzV0?t=205](https://youtu.be/KQiVLEhzzV0?t=205)

### Potential resources to find a C library for the MFRC522:
* [https://github.com/luisfg30/rfid](https://github.com/luisfg30/rfid)
* [https://github.com/SamEA/MRFC522_RFID](https://github.com/SamEA/MRFC522_RFID)
* [https://github.com/asif-mahmud/MIFARE-RFID-with-AVR](https://github.com/asif-mahmud/MIFARE-RFID-with-AVR)
* Multiple libraries here - [https://www.avrfreaks.net/forum/use-rfid-mifare-rc522-spi](https://www.avrfreaks.net/forum/use-rfid-mifare-rc522-spi)
