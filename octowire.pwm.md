[Return to main page](./)

# octowire.pwm module

PWM (Pulse Width Modulation) protocol class.
    
The PWM protocol allows controlling the PWM (Pulse Width Modulation) pins of Octowire (GPIO8 to GPIO11).

    class octowire.pwm.PWM(serial_instance)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [set](#setfrequency1000000-duty_cycle500)
- [stop](#stop)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
OPCODE = b"\x09"
OPERATION_SET = b"\x01"

PWM0 = 0
PWM1 = 1
PWM2 = 2
PWM3 = 3
```

-----------------------------
## set(frequency=1000000, duty_cycle=500)

Set the PWM.

*frequency*: PWM frequency (0Hz to 100MHz).

*duty_cycle*: Duty cycle in per mille (0 to 1000‰).

**Return**: 6 Bytes (4 bytes for effective frequency + 2 bytes for effective duty cycle).


-----------------------------
## stop():

Stop the PWM mode.

**Return**: Nothing.


-----------------------------
## Example

```python
import serial
import time

from octowire.utils.serial_utils import detect_and_connect
from octowire.pwm import PWM


# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if s_octowire is not None:
    # Instantiate the PWM interface
    pwm_interface = PWM(serial_instance=s_octowire, pwm_pin=PWM.PWM0)

    try:
        # Set the PWM
        resp = pwm.set(frequency=1000000, duty_cycle=500)
        frequency, duty_cycle = struct.unpack("<LH", resp)
        print("frequency: {} / duty_cycle: {}".format(frequency, duty_cycle))
        # Wait
        time.sleep(10)
        # Stop the PWM
        pwm.stop()
    except (Exception, ValueError) as err:
        print(err)
```