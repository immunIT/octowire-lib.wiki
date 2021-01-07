[Return to main page](./)

# octowire.logic module

Logic analyzer class.

    class octowire.logic.Logic(serial_instance)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [sniff](#snifftrigger_gpio_pin-samples-samplerate)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
OPCODE = b'\x08'
OPERATION_SNIFF = b'\t'
```

-----------------------------
## sniff(trigger_gpio_pin, samples, samplerate)

Collect samples from IO8 to IO15 when PIN changes.

*trigger_gpio_pin*: GPIO trigger pin.
Start sniffing when a change is detected on the trigger pin.
Setting it to an invalid pin number (16 or higher) will start the sniffing process immediately, without waiting for any I/O change.

*samples*: The number of samples (maximum: 131072).

*samplerate*: The sample rate (speed in Sample Per Second).
1 000 000 = 1MSPS (Authorized speed: 3 000 000 (3MSPS), 1 000 000 (1MSPS), 500 000 (500kSPS), 100 000 (100kSPS))

**Return**: A byterarray of samples.

*return type*: byterarray.


-----------------------------
## Example

```python
import serial
import csv
from octowire.utils.serial_utils import detect_and_connect
from octowire.utils.Logger import Logger
from octowire.logic import Logic

def get_bits(b):
    arr = []
    for i in range(8):
        arr.append((b >> i) & 1)
    return arr

samplerate = 1000000

# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if isinstance(s_octowire, serial.Serial):
    # Initialize the Logic instance.
    logic_instance = Logic(serial_instance)

    # Start sniffing
    samples = logic_instance.sniff(trigger_gpio_pin=8, samples=131072, samplerate=samplerate)

    # Save the samples in a CSV file compatible with pulseview.
    with open('capture.csv', 'w', newline='') as file:
        writer = csv.writer(file)

        # 1 channel = 1 bit. 1 byte = state of channel IO8 to IO15 at a given time.
        for sample_byte in samples:
            bits = get_bits(sample_byte)
            writer.writerow(bits)

    # Print message using octowire framework format.
    logic_instance.logger.handle("Use the following command line to open the capture in pulseview: "
                                 "'pulseview.exe -i {} -I csv:samplerate={}'".format("capture.csv", samplerate),
                                 logic_octo.logger.SUCCESS)
```
