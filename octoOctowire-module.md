[Return to main page](./Home.md)

# octowire.octowire module

The Octowire superclass.

    class octowire.octowire.Octowire(serial_instance=None)
        Bases: object

Every protocol should inherit from this. It implements basic functionality common to any use case.

It should not be instantiated directly.

**Table of Contents**

- [mode property](#mode-property)
    - [mode setter](#mode-setter)
- [ensure_binary_mode](#ensure_binary_mode)
- [ensure_text_mode](#ensure_text_mode)
- [get_octowire_version](#get_octowire_version)
- [is_connected](#is_connected)
- [octowire_status_is_valid](#octowire_status_is_valid)
- [Example](#example)


-----------------------------
## mode *property*

### mode getter

Sends the 0x0a character to detect the current mode (binary or text) and returns it.

**Return**:

- ```b``` for binary mode
- ```t``` for text mode.

*Return type*: string.

### mode setter

Configure the Octowire's mode.

- ```t``` to enter text mode.
- ```b``` to enter binary mode.


-----------------------------
## ensure_binary_mode()

Ensure that the Octowire is in binary mode. Else enter it.

**Return**:

- ```True``` if the Octowire successfully entered binary mode.
- ```False``` otherwise.

*Return type*: boolean.


-----------------------------
## ensure_text_mode()

Ensure that the Octowire is in text mode. Else enter it.

**Return**:

- ```True``` if the Octowire successfully entered text mode.
- ```False``` otherwise.

*Return type*: boolean.


-----------------------------
## get_octowire_version()

Returns the Octowire version.

**Return**: The Octowire's current version.

*Return type* string.


-----------------------------
## is_connected()

Check Octowire serial port connection status.

**Return**:

- ```True``` if the Octowire is connected.
- ```False``` otherwise.

*Return type*: boolean.


-----------------------------
## octowire_status_is_valid()

Determine whether the Octowire is in binary mode.

**Return**:

- ```True``` if the Octowire is in binary mode.
- ```False``` otherwise.

*Return type*: boolean.


-----------------------------
## Example

```python

import serial

from octowire.octowire import Octowire
from octowire.utils.serial_utils import detect_and_connect

# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if isinstance(s_octowire, serial.Serial):
    c_octowire = Octowire(s_octowire)

    # returns the current Octowire's mode (binary or text)
    print(c_octowire.mode)

    # Unsure that the Octowire is in binary mode
    c_octowire.ensure_binary_mode()
    # OR
    c_octowire.mode = "b"

    # Print the Octowire version
    print(c_octowire.get_octowire_version)
```
