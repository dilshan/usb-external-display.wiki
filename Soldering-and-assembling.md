Following tools are necessary to assemble the seven segment display module:

* Soldering iron with tiny tip (or SMD rework station)
* Solder
* Solder flux
* A couple of tweezers
* Bench magnifying glass or microscope
* Nipper or cutting tool

During soldering try to solder small SMD components first. To overcome most of the problems we recommend to solder this board in the following order:

* Solder U1 (STM32F103CBT6) IC first. 
* Next solder C4, C3, C9, R1, C8, C6, R13, R14
* Solder J2 header

After soldering above components, connect "ST-Link V2 programmer" to the J2 terminal and flash the U1 MCU. The programming procedure is described in the following section of the documentation.

Following the firmware upload, solder rest of the components as listed below: