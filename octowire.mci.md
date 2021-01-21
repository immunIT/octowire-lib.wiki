[Return to main page](./)

# octowire.mci module

MCI protocol class.

The MCI protocol allows access to the Octowire's Memory Card interface.

Memory cards are block devices; as such, all transfers are performed on 512-byte chunks referred to as 'blocks'.

An abstraction level is provided by the Octowire library to allow reading and writing at any address 
    

    class octowire.mci.MCI(serial_instance)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [detect](#detect)
- [transmit](#transmitdata-start_addr-keep_existing=True)
- [receive](#receivesize-start_addr)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
OPCODE = b"\x0d"
OPERATION_DETECT = b"\x01"
OPERATION_TRANSMIT = b"\x02"
OPERATION_RECEIVE = b"\x03"
```

-----------------------------
## detect()

Detect MCI interface and return 3 Bytes containing Status, Type, Version and 4 Bytes for the Capacity in KB information.

**Return**: Dictionary containing the status, type, version and capacity.

```python
{
    'status': 0,
    'status_str': 'OK',
    'type': 2,
    'type_str': 'SDHC (Secure Digital high Capacity)',
    'minor_version': 0,
    'major_version': 3,
    'version_str': '3.0',
    'capacity': 3922944
}
```

### Raw values interpretation

#### Status

| Status     | Description      |
| ---------- | ---------------- |
| 0x00 	     | OK               |
| 0x01 	     | Initializing     |
| 0x02       | Error            |
| 0x03       | No media present |

#### Type

| Type | Description                           |
| ---- | --------------------------------------|
| 0x00 | SD (Secure Digital)                   |
| 0x01 | MMC (MultiMedia Card)                 |
| 0x02 | SDHC (Secure Digital High Capacity)   |
| 0x03 | MMCHC (MultiMedia Card High Capacity) |
| 0x04 | SDIO (Secure Digital I/O)             |
| 0x05 | Combo (SD + SDIO)                     |
| 0x06 | Combo HC (SDHC + SDIO)                |
| 0x07 | Unknown                               |


-----------------------------
## transmit(data, start_addr, keep_existing=True)

Transmit data through the MCI interface.

*data*: the data (bytes) to send through the MCI interface.

*start_addr*: The address at which to start writing.

*keep_existing*: If true, keep any pre-existing when writing incomplete blocks.

**Return**: Nothing.


-----------------------------
## receive(size, start_addr)

Receives the number of bytes from the MCI interface.

*size*: the number of bytes to receive.

*start_addr*: The address at which to start reading.

**Return**: the read bytes.

*Return type*: bytearray.


-----------------------------
## Example

```python
import serial

from octowire.mci import MCI
from octowire.utils.serial_utils import detect_and_connect


# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if s_octowire is not None:
    # Instantiate the MCI interface
    mci_interface = MCI(serial_instance=s_octowire)

    try:
        # Detect MCI interface
        resp = mci_interface.detect()
        print(f"Detect information:\n   - Status: {resp['status_str']}\n   - Memory type: {resp['type_str']}\n"
              f"   - Version: {resp['version_str']}\n   - Capacity: {resp['capacity']} KB")
        
        # Write into an SD card
        with open("test.txt", 'rb') as file:
            data = file.read()
            mci_interface.transmit(data, 0x1337)
            
        # Read 65745 bytes from the SD card, starting from block 0
        content = mci_interface.receive(65745, 0x1337)
        # Save the read bytes into "sdcard_content.txt"
        with open("sdcard_content.txt", 'wb') as file:
            file.write(content)

    except (Exception, ValueError) as err:
        print(err)
```