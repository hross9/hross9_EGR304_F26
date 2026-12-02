---
title: PCB
---

From the original design, the finalized PCB didn't change, but some connections were adjusted. Pins 2 and 3 on the barrel jack -J1- were connected and grounded. The fuse holder was soldered onto male headers as the holes weren't fabricated to the correct size. Pins 1 and 4 on the button were connected and grounded. R12 resistor was swapped for a 1k resistor rather than a 10k. Pin 3 on the voltage regulator -U1- was connected directly to pin 1 on R9 due to a mismatched net connection. Pin 1 on U2 was rewired to pin 6 on the microcontroller and pin 2 was disconnected to properly power the board. Due to sizing issues, the microcontroller is disconnected from the PCB and the important connections were done with male headers and jumper wires.

<img width="832" height="897" alt="image" src="https://github.com/user-attachments/assets/b3127c5b-64b3-4405-a333-906b98c6be82" />
Figure 1: Top Copper Layer of the PCB design

<img width="822" height="885" alt="image" src="https://github.com/user-attachments/assets/57106dc5-7396-4074-ba00-25d6e021ff7f" />
Figure 2: Bottom Copper Layer of the PCB design

The PDFs for the PCB can be found [here](https://github.com/user-attachments/files/35758833/PCB.PDF.zip) and the zip file for the project can be found [here](https://github.com/user-attachments/files/35758846/PIC_HR.zip).
