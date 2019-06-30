In Direct mode display module show characters which arrives in its serial input buffer. This mode works with any serial terminal software which including _Minicom_, _Putty_, etc. 

### Serial parameters for direct mode

To work with this mode user need to configure serial terminal with correct device path/name. For example, in Linux based systems this display module is available in _**/dev/ttyACM**0_ or similar path. In Windows-based systems, this module can accessible using "_**COM**3_" or similar port name.

In most cases, this device operates with any baud rate and default serial settings. By default, we suggest using standard 8-N-1 configuration to connect with this device.

| Parameter  | Recommended value |
|------------|-------------------|
| Baud rate  | 115200            |
| Start bit  | 1                 |
| Data bit   | 8                 |
| Parity bit | 0 (No)            |
| Stop bit   | 1                 |

### Send data using serial APIs and libraries

Following Python code demonstrate how to access the display module in "direct mode".

```python
import serial

device = serial.Serial('/dev/ttyACM0')
if device.is_open:
	device.write(13)
	device.write(str.encode('-360'))
	device.close()
```

In "direct mode" line feed (0x0A) or carriage return (0x0D) characters clear the display. The bell character (0x07) can use to trigger the built-in speaker.