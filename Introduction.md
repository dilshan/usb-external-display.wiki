# USB seven segment display module documentation

## Introduction

This project is about an open source, USB based, 10 digit seven segment display unit. This unit is specifically designed to work with _POS_ systems and banking applications. Initially, this system is developed to work with PC based systems, and later it was modified to work with other platforms and applications.

To simplify the communication interface this unit is designed to emulate a COM port in the host terminal. Because of this feature, this module can work with many systems without having any additional device driver(s).

To extend the scope of this unit, it also comes with an option to switch between "_direct mode_" and "_API mode_". In "_direct mode_" application or host device can directly send characters to the display unit over the emulated serial communication channel.  

The "_API mode_" is intended to provide more extensive features with this unit. All the "_API mode_" functionalities of this display module are described in the [API mode](https://github.com/dilshan/usb-external-display/wiki/API-mode) section of this documentation.

This USB external display unit is designed around _STM32F103CB_ MCU. The firmware of this display unit operates with most of the _STM32F103_ series MCUs, which including _STM32F103C8T6_ based Blue Pill board.

The dimensions of the PCB is 149.6mm × 44mm and designed as two layer board. To overcome the PCB manufacturing cost, we employ many surface-mounted components into the design.


