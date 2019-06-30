The firmware of this display module is developed using _Atollic TrueStudio_, GCC toolchain, and _STM32Cube_. To compile and build the firmware we recommended to use the latest version of [_Atollic TrueStudio_](https://atollic.com/truestudio/) and GCC toolchain. 

The compilation process is straightforward and it does not need any additional libraries or configurations. For more details check the documentation of [_Atollic TrueStudio_](http://gotland.atollic.com/resources/manuals/8.0.0/Atollic_TrueSTUDIO_for_ARM_User_Guide.pdf) and [_STM32Cube_](https://www.st.com/content/st_com/en/stm32cube-ecosystem.html).

### Uploading firmware to the STM32 MCU

There are a couple of methods available to upload firmware to the _STM32F103CBT6_ MCU. The most recommended approach is to use the [_ST-Link V2 Programmer & Emulator_](https://www.st.com/en/development-tools/st-link-v2.html). This module is designed to work with most of the _ST-Link V2 programmers_ and [clones](https://www.adafruit.com/product/2548). 

![ICDP port](https://raw.githubusercontent.com/wiki/dilshan/usb-external-display/images/icdp-port2.jpg)

To flash the display module _ST-Link V2 programmer_ needs to connect with _ICDP_ port (**J2**). The wiring connections between _ICDP_ port (**J2**) and programmer are stated in the following table.

| ICDP (J2) | ST-Link V2    |
|-----------|---------------|
| 3.3V      | 3.3V (or 3V3) |
| DATA      | SWDIO         |
| CLK       | SWCLK         |
| GND       | GND           |

To upload the firmware, we suggest using _STM32 ST-LINK Utility_ (_STSW-LINK004_) software. This utility is available to download at [STSW-LINK004 product page at st.com](https://www.st.com/en/development-tools/stsw-link004.html).

Once the physical connection is established use following steps to connect the display module with _ST-LINK Utility_ software:

* Disconnect USB connection with the display board.
* Launch _STM32 ST-LINK Utility_ and open _Target_ > _Setting_ window and adapter change settings as follows:

| Option                  | Value              |
|-------------------------|--------------------|
| Port                    | SWD                |
| Mode                    | Connect under rest |
| Debug in low power mode | Enable             |
| Reset mode              | Hardware reset     |

![Settings window](https://raw.githubusercontent.com/wiki/dilshan/usb-external-display/images/st-link-settings.jpg)

* Close the settings window.
* Short-circuit (close) **SW1** jumper with a metal tweezer and press _Target_ > _Connect_ menu option in the _STM32 ST-LINK Utility_.

![SW1 jumper](https://raw.githubusercontent.com/wiki/dilshan/usb-external-display/images/reset-jumper.png)

* Release (open) **SW1** jumper and then _STM32 ST-LINK Utility_ should connect with the MCU.
* Load compiled firmware into the _STM32 ST-LINK Utility_ using _File_ > _Open File..._ menu option.
* Flash new firmware using _Target_ > _Program_ option. 
* After the firmware update, disconnect ICDP link by clicking _Target_ > _Disconnect_.
* Detach _ST-Link V2 programmer_ from the board.