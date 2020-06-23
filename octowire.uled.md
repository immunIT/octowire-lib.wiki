[Return to main page](./)

# octowire.uled module

User LED class.

    class octowire.uled.ULED(serial_instance)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [state property](#property)
    - [state getter](#state-getter)
    - [state setter](#state-setter)
- [toggle](#toggle)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
LED_OFF = 0
LED_ON = 1
OPCODE = b'\x07
```


-----------------------------
## state *property*

### state getter

Returns the state of the user LED.

**Return**: The user LED state.

- ```0``` for off.
- ```1``` for off.

*Return type*: int.

### state setter

Change the user LED state.

- ```0``` for off.
- ```1``` for on.


-----------------------------
## toggle()

This function inverts the current state of the user LED.

**Return**: Nothing.


-----------------------------
## Example

```python
import serial
import time
from octowire.utils.serial_utils import detect_and_connect
from octowire.uled import ULED


# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if s_octowire is not None:
    # Instantiate the ULED class.
    user_led = ULED(s_octowire)

    # Turn on the user LED
    user_led.state = ULED.LED_ON

    # indefinitely toggle the user LED
    while True:
        time.sleep(1)
        user_led.toggle()

```
