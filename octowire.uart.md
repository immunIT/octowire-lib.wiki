[Return to main page](./)

# octowire.uart module

UART protocol class.

    class octowire.uart.UART(serial_instance, bus_id)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [configure](#configurebaudrate115200)
- [in_waiting](#in_waiting)
- [passthrough](#passthrough)
- [receive](#receivesize-timeoutnone)
- [transmit](#transmitdata)
- [Example](#examples)


-----------------------------
## Constants

Default constants available when using the library.

```python
BUS_0 = 0
BUS_1 = 1
OPCODE = b'\x0a'
OPERATION_CONFIGURE = b'\x01'
OPERATION_IN_WAITING = b'\x04'
OPERATION_PASSTHROUGH = b'\x05'
OPERATION_RECEIVE = b'\x03'
OPERATION_TRANSMIT = b'\x02'
```


-----------------------------
## configure(baudrate=115200)

Configure the UART bus baudrate.

*baudrate*: The UART baudrate. Default: 115200.

**Return**: Nothing.


-----------------------------
## in_waiting()

Get available size (waiting to be read) from the UART buffer.

**Return**: the number of bytes waiting to be read from the UART bus buffer.

*Return type*: int.


-----------------------------
## passthrough()

Enter passthrough mode (bridge mode).

**Return**: Nothing.


-----------------------------
## receive(size)

Receive the requested number of bytes from the UART interface.

*size*: the number of bytes to receive.

**Return**: the read bytes.

*Return type*: Bytes


-----------------------------
## transmit(data)

Transmit data over the UART interface.

*data*: the payload to send over the UART interface.

**Return**: Nothing.


-----------------------------
## Examples

```python
import serial

from octowire.uart import UART
from octowire.utils.serial_utils import detect_and_connect


# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if s_octowire is not None:
    # Instantiate and configure the UART interface
    uart_instance = UART(serial_instance=s_octowire, interface_id=UART.INTERFACE_1)
    uart_instance.configure(115200)

    # 1st example: Enter UART passthrough mode
    # Enter passthrough mode
    uart_instance.passthrough()

    # 2nd example: Send and receive bytes over the UART interface
    # Send 5 Bytes
    uart_instance.transmit(b'\x48 \x65 \x6c \x6c \x6f')
    # Get available size (waiting to be read) from the UART buffer.
    resp_len = uart_instance.in_waiting()
    # Read the response
    uart_instance.receive(resp_len)
```