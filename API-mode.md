This mode consists of 8 functions and all these functions are described below. 

***

### Clear display

Clear all 10 digits of the display module. This function does not require any additional parameters.

![5E|30](https://raw.githubusercontent.com/wiki/dilshan/usb-external-display/images/api/f0.svg)

**Function (Fn)**: 0x30

***

### Set display message

Update display of the module with the specified digit array.

![5E|31|M0|M1|M2|M3|M4|M5|M6|M7|M8|M9](https://raw.githubusercontent.com/wiki/dilshan/usb-external-display/images/api/f1.svg)

**Function (Fn)**: 0x31

**M0 - M9**: Character array to display on the module.

***

### Set system time

Change the system time of the display module. 

![5E|32|H0|M0|S0](https://raw.githubusercontent.com/wiki/dilshan/usb-external-display/images/api/f2.svg)

**Function (Fn)**: 0x32

**H0**: Hour in 24-hour format. Value of this byte must between 0 to 23.

**M0**: Minute. Value of this byte must between 0 to 59.

**S0**: Seconds. Value of this byte must between 0 to 59.

***

### Set system date

Change the system date of the display module. This function is not available in version 1.0 firmware due to limitation of the STM32F103 series MCUs.

