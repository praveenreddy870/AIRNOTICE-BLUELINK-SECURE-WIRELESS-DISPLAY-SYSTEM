# AIRNOTICE BLUELINK – SECURE WIRELESS DISPLAY SYSTEM


## OBJECTIVE:
AirNotice BlueLink – Secure Wireless Display System is
developed as a modern alternative to traditional notice boards. The
system uses a smartphone-based Android application to send messages
wirelessly via Bluetooth. Upon receiving the message, the
microcontroller verifies a predefined security code, extracts the notice
text, and presents it on a dot-matrix LED display with a scrolling effect.
This system ensures secure, flexible, and effortless communication
suitable for schools, offices, public areas, and announcement-based
environments.
### HARDWRAE REQUIREMENTS:
 LPC2148

 4 - 8x8 DOT MATRIX DISPLAYS

 74HC573 (LATCH)

 74HC164 (SHIFT REGISTER)

 AT25LC512 (EEPROM)

 HC-05 BLUETOOTH MODULE

 DB-9 CABLE/USB-UART CONVERTER
### SOFTWARE REQUIREMENTS:
 KEIL C Compiler

 PROGRAMMING IN EMBEDDED C

 Flash Magic

### DOT MATRIX DISPLAY: 
Dot matrix display connections are established with the help of two 
different IC’S. Those are 74HC164 (8-bit serial-in, parallel-out shift register) & 
74HC573 (Octal D-type transparent latch).

### WORKING FLOW

1.System initializes peripherals.

2.Reads message from EEPROM.

3.Scrolls message on Dot Matrix.

4.Receives new message via Bluetooth.

5.Checks passkey.

6.Stores message in EEPROM.

7.Displays updated message

