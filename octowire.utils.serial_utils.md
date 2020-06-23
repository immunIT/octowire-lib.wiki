[Return to main page](./)

# octowire.utils.serial_utils tools

Octowire's serial utilities.

**Table of Contents**

- [detect_and_connect](#detect_and_connect)
- [detect_octowire](#detect_octowire)
- [octowire_serial](#octowire_serialserial_name)
- [Example](#example)


-----------------------------
## detect_and_connect()

This function attempts to determine Octowire's serial port and automatically connect to it.

**Return**: Serial instance or None if an error occurred.

*Return type*: serial.Serial instance or None.


-----------------------------
## detect_octowire()

Iterates over serial devices to find the Octowire and print its current mode (bootloader or firmware).

**Return**: Octowire port name or None.

*Return type*: str or None.


-----------------------------
## octowire_serial(serial_name)

Connects to the Octowire with the correct baudrate value and sets the current datetime.

*serial_name*: Octowire serial port name.

**Return**: Serial instance or None if an error occurred.

*Return type*: serial.Serial instance or None.


-----------------------------
## Example

```python
import serial
from octowire.utils.serial_utils import detect_and_connect
from octowire.utils.serial_utils import detect_octowire
from octowire.utils.serial_utils import octowire_serial
from octowire.utils.Logger import Logger

# Detect octowire
serial_port_name = detect_octowire()

# If serial_port_name is not None, connect to the Octowire
if serial_port_name:
    s_octowire = octowire_serial(serial_port_name)

# Otherwise, try detect_and_connect function
s_octowire = detect_and_connect()
```
