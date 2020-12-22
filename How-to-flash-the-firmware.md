## Introduction

In order to make flashing the firmware easier, I've created a batch file that will sort of automate the process of flashing the firmware. This file is located in /soarers-files/firmware/ and is called install-firmware.bat. For this method to work, you must have the Arduino IDE installed as this method uses AVRDUDE that is bundled with the IDE to flash the firmware. Also, text in **bold** means it's important.

## Description of Steps

1. Before we do anything, the program asks if the Arduino IDE is installed. If answer is no, the program will prompt you to download and install the IDE, then press any key to continue. 

2. Now, paste the file path of the firmware file. For example, this is what mine looks like when pasted: "C:\Users\vaugerbird\Documents\GitHub\Soarers-Dongle\soarers-files\fimware\Soarer_at2usb_v1.12_atmega32u4.hex". If you don't know how to copy the path, this can be done either by dragging and dropping the firmware file on the open window, or selecting the file, clicking "Home" at the top of the window and lastly clicking "Copy path". 

3. At this point it should be asking you to put the dongle into programming mode. Before doing any of these steps, I recommend opening Device Manager to view the port of the ATMega while in programming mode. To enter programming you need to short the RESET and GND pads on the bottom of the board with something metallic like a jumper or some tweezers. You need to connect the pads 2x quickly for the ATMega to enter the programming mode for 8 seconds, which should be enough time for you to figure out what port the dongle is on when in programming mode. **Take note of the port, and continue to the next step.**

4.