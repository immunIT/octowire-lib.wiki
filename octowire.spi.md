[Return to main page](./)

# octowire.spi module

The SPI protocol class.

    class octowire.spi.SPI(serial_instance, bus_id)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [configure](#configurebaudrate1000000-clock_polarity0-clock_phase0)
- [receive](#receivesize)
- [transmit](#transmitdata)
- [transmit_receive](#transmit_receivedata)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
BUS_0 = 0
BUS_1 = 1
OPCODE = b'\x0b'
OPERATION_CONFIGURE = b'\x01'
OPERATION_RECEIVE = b'\x03'
OPERATION_TRANSMIT = b'\x02'
OPERATION_TRANSMIT_RECEIVE = b'\x04'
```


-----------------------------
## configure(baudrate=1000000, clock_polarity=0, clock_phase=0)

Configure the SPI bus (baudrate, clock phase and clock polarity).

*baudrate*: The SPI baudrate (speed) in Hz. Default: 1MHz.
1MHz = 1000000. Minimum of 240kHz - Maximum of 60MHz.

*clock_polarity*: SPI clock polarity. Default 0.

*clock_phase*: SPI clock phase. Default 0.

**Return**: Nothing.


-----------------------------
## receive(size)

This function receives the requested number bytes from the SPI interface.

*size*: The number of bytes to receive.

**Return**: the read bytes.

*Return type*: Bytes.


-----------------------------
## transmit(data)

This function transmits data over the SPI interface.

*data*: The payload to send over the SPI interface.

**Return**: Nothing.


-----------------------------
## transmit_receive(data)

Transmit and receive data simultaneously on the SPI interface.

*data*: The payload to send over the SPI interface.

**Return**: the read bytes.

*Return type*: Bytes.


-----------------------------
## Example

Read SPI flash memory.
```python
import hexdump
import serial
import struct
from octowire.utils.serial_utils import detect_and_connect
from octowire.utils.Logger import Logger
from octowire.gpio import GPIO
from octowire.spi import SPI


sector_size = 0x1000
sector_addr = 0x00

# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if s_octowire is not None:
    # Configure SPI chip select
    chip_select = GPIO(serial_instance=s_octowire, gpio_pin=0)
    chip_select.direction = GPIO.OUTPUT

    # Chip Select disabled
    chip_select.status = 1

    # Initialize SPI interface
    flash_interface = SPI(serial_instance=s_octowire, bus_id=SPI.BUS_0)

    # Configure SPI interface. Clock 5MHz, polarity 0 and phase 0
    flash_interface.configure(baudrate=5000000, clock_polarity=0, clock_phase=0)

    # Data = FLASH Read cmd '0x03' + Sector address (3 Bytes)
    cmd = b"\x03" + (struct.pack(">L", sector_addr)[1:])

    try:
        # Chip Select enabled
        chip_select.status = 0

        # SPI transmit
        flash_interface.transmit(cmd)

        # Receive one sector (1024 bytes)
        sector = flash_interface.receive(sector_size)

        # Chip Select disabled
        chip_select.status = 1

        # Print result
        hexdump.hexdump(sector)
    except (Exception, ValueError) as err:
        Logger().handle(err, Logger.ERROR)
```
