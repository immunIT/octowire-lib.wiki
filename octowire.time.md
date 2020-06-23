[Return to main page](./)

# octowire.time module

Octowire’s time class.

    class octowire.time.Time(serial_instance)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [get_time](#get_time)
- [set_time](#set_timeyear-month-day-hour-minute-second)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
OPCODE_GET_TIME = b'\x05'
OPCODE_SET_TIME = b'\x06'
```


-----------------------------
## get_time()

Returns the current internal time string of the Octowire.

**Return**: The current internal time string.

*return type*: bytes.


-----------------------------
## set_time(year, month, day, hour, minute, second)

Sets the Octowire’s internal time accordingly the current date and time arguments.

*year*, *month*, *day*, *hour*, *minute*, *second*: Date and time (int).

**Return**: Nothing.


-----------------------------
## Example

```python
import serial
import time
import datetime
from octowire.utils.serial_utils import detect_and_connect
from octowire.utils.Logger import Logger
from octowire.time import Time


# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if s_octowire is not None:
    octowire_time = Time(s_octowire)

    # Get and print current Octowire's time.
    print("Current Octowire time: {}".format(octo_time.get_time()))

    # Set Octowire's time.
    date = datetime.datetime.now()
    octo_time.set_time(year=date.year, month=date.month, day=date.day,
                       hour=date.hour, minute=date.minute, second=date.second)

    print("Current Octowire time: {}".format(octo_time.get_time()))
```
