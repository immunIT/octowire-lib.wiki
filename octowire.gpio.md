[Return to main page](./)

# octowire.gpio module

The GPIO protocol class.

    class octowire.gpio.GPIO(serial_instance, gpio_pin)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [direction property](#direction-property)
    - [direction getter](#direction-getter)
    - [direction setter](#direction-setter)
- [pull property](#pull-property)
    - [pull getter](#pull-getter)
    - [pull setter](#pull-setter)
- [read](#read)
- [status property](#status-property)
    - [status getter](#status-getter)
    - [status setter](#status-setter)
- [toggle](#toggle)
- [Example](#markdown-header-example)


-----------------------------
## Constants

Default constants available when using the library.

```python
INPUT = 1
OPCODE = b'\x08'
OPERATION_DEACTIVATE_PULL = b'\x05'
OPERATION_INPUT = b'\x02'
OPERATION_OUTPUT = b'\x01'
OPERATION_PULLDOWN = b'\x04'
OPERATION_PULLUP = b'\x03'
OPERATION_READ_PIN = b'\x08'
OPERATION_SET_PIN_HIGH = b'\x06'
OPERATION_SET_PIN_LOW = b'\x07'
OUTPUT = 0
PULL_DISABLE = None
PULL_DOWN = 1
PULL_UP = 0
```

-----------------------------
## direction *property*

### direction getter

GPIO pin direction getter.

**Return**: The pin direction

- ```0``` for output.
- ```1``` for input.

*Return type*: int.

### direction setter

Configure GPIO pin direction.

- ```0``` for output.
- ```1``` for input.


-----------------------------
## pull *property*

### pull getter

Return the pull config (up, down or deactivated).

**Return**: The pull configuration.

- ```0``` for up.
- ```1``` for down.
- ```None``` for deactivated.

*Return type*: boolean.

### pull setter

Configure the pull resistor.

- ```0``` for up.
- ```1``` for down.
- ```None``` for deactivated.


-----------------------------
## read()

Return the status of an input pin.

**Return**: The status of the pin

- ```0``` for low.
- ```1``` for high.

*Return type*: int.


-----------------------------
## status *property*

### status getter

Return the current output pin status.

**Return**: Pin status (0 for low, 1 for high)

- ```0``` for low.
- ```1``` for high.

*Return type*: int.

### status setter

Configure a GPIO output pin to low or high.

- ```0``` for low.
- ```1``` for high.


-----------------------------
## toggle()

Toggle a GPIO output pin (switch between low and high).

**Return**: Nothing.


-----------------------------
## Example

```python

import serial

from octowire.gpio import GPIO
from octowire.utils.serial_utils import detect_and_connect

# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if isinstance(s_octowire, serial.Serial):
    try:
        # Init GPIO ports
        gpio_output = GPIO(serial_instance=serial_instance, gpio_pin=8)
        gpio_input = GPIO(serial_instance=serial_instance, gpio_pin=9)

        # Set GPIO ports direction
        gpio_output.direction = GPIO.OUTPUT
        gpio_input.direction = GPIO.INPUT

        # Set pull up resistor
        gpio_input.pull_resistor = GPIO.PULL_UP

        # Configure the GPIO output status
        gpio_output.status = 1

        # continuously toggle GPIO pin 8 and read GPIO pin 9 status
        time.sleep(1)
        while True:
            gpio_output.toggle()
            stat = gpio_input.read()
            print("read GPIO pin 9 status: {}".format(stat))
            time.sleep(1)
    except ValueError as err:
        print(err)
```
