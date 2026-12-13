Retro PC Keyboard for a Heathkit H89

This project is to convert a dead H89 from 1981 into a working computer that still retains the CPU board, Keyboard, and case of the original.
The Video and Terminal Logic portion of the H89 were badly damaged (blown capacitors, bad CRT tube, and a power supply that caught fire.)
The Keyboard, case, CPU Board, and accessory cards look salvageable.

Step one involves converting the keyboard into a USB device, so it can be used with a modern computer that will replace the terminal half of the H89.

The Keyboard is connected to a Raspberry Pi Pico.  On the Pico is CircuitPython, Adafruit's HID libraries, KMK Keyboard Firmware, and finally the code-H19A.py script (rename as code.py) to execute on power-on.

The comments in the code-H19A.py file describe the connection between the Pico and the Keyboard's 34 pin connector.
The other files are supporting documentation (the schematics of the keyboard from the Heathkit H19A Manual and a photo of the project up to this point.)

Many thanks to Lee Smith for the initial code for Commodore 64 and Atari XE Keyboards that got me started on this Heathkit keyboard.  His work can be found at https://github.com/midicdj1000/RETRO-PICO-KMK-Keyboards 
