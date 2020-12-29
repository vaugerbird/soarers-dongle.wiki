# HERE'S A BIG FAT WARNING! NONE OF THESE METHODS ARE TESTED YET ON THE REAL HARDWARE! I WAS ONLY ABLE TO TEST THE ARDUINO ONE WITH A PRO MICRO!

<br>
<br>

# Atmel Bootloader (FLIP, Easiest I hope)

**ATM, I have no steps for this method. I will investigate more when I get the parts for my board in the coming weeks.**

<br>

# Arduino Bootloader (AVRDUDE, Medium*)

## Introduction

**This method requires you to have the Arduino bootloader installed on the ATMega. That means you may need to use an ISP to flash the bootloader. For the required info to flash the bootloader, read the section below about flashing with ISP.**

In order to make flashing the firmware easier, I've created a batch file that will sort of automate the process of flashing the firmware. This file is located in /soarers-files/firmware/ and is called install-firmware.bat. For this method to work, you must have the Arduino IDE installed as this method uses AVRDUDE that is bundled with the IDE to flash the firmware. Also, text in **bold** means it's important.

## Description of Steps

1. Before we do anything, the program asks if the Arduino IDE is installed. If answer is no, the program will prompt you to download and install the IDE, then press any key to continue. 

2. Now, paste the file path of the firmware file. For example, this is what mine looks like when pasted: "C:\Users\vaugerbird\Documents\GitHub\Soarers-Dongle\soarers-files\fimware\Soarer_at2usb_v1.12_atmega32u4.hex". If you don't know how to copy the path, this can be done either by dragging and dropping the firmware file on the open window, or selecting the file, clicking "Home" at the top of the window and lastly clicking "Copy path". 

3. At this point it should be asking you to put the dongle into programming mode. Before doing any of these steps, I recommend opening Device Manager to view the port of the ATMega while in programming mode. To enter programming mode, you need to short the RESET and GND pads on the bottom of the board with something metallic like a jumper or some tweezers. You need to connect the pads 2x quickly for the ATMega to enter the programming mode for 8 seconds, which should be enough time for you to figure out what port the dongle is on in Device Manager. **Take note of the port, and continue to the next step.**

4. This step is easy, all you need to do is enter the port number that you had taken note of in the previous step. Before continuing, ensure that the ATMega is still in programming mode. If it isn't, reset the ATMega twice quickly as outlined previously.

5. You should be done! If there are no error messages from AVRDUDE, then you can press any key to exit the program and be done. If there are errors, continue to the troubleshooting section.

## Troubleshooting

<br>

# No Bootloader (ISP, HARDEST)

## Introduction

Well, you done goofed and corrupted the bootloader. Or you just like doing things the hard way. In either case, for this method you will need some sort of ISP like an Arduino as ISP or FTDI breakout. You will also need to solder wires to the pads on the back on the PCB. I will finish this part of the tutorial when I get the board done. 