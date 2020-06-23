[Return to main page](./)

# octowire.i2c module

The I2C protocol class.

    class octowire.i2c.I2C(serial_instance, bus_id)
        Bases: octowire.octowire.Octowire

**Table of Contents**

- [Constants](#constants)
- [configure](#configurebaudrate1000000)
- [receive](#receivesize-i2c_addr-int_addr-int_addr_length)
- [transmit](#transmitdata-i2c_addr-int_addr-int_addr_length)
- [scan](#scan)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
BUS_0 = 0
BUS_1 = 1
OPCODE = b'\x0c'
OPERATION_CONFIGURE = b'\x01'
OPERATION_RECEIVE = b'\x03'
OPERATION_SCAN = b'\x04'
OPERATION_TRANSMIT = b'\x02'
```


-----------------------------
## configure(baudrate=1000000)

Configure the I2C bus baudrate.

*baudrate*: The I2C baudrate (speed) in Hz. Default: 1MHz.

**Return**: Nothing.


-----------------------------
## receive(size, i2c_addr, int_addr, int_addr_length)

Receive a number of bytes from the I2C interface.

*size*: the number of bytes to receive.

*i2c_addr*: The target chip I2C address.

*int_addr*: The internal address (internal to the device) from which to read data.

*int_addr_length*: The internal address length.

**Return**: the read bytes

*Return type*: bytes


-----------------------------
## transmit(data, i2c_addr, int_addr, int_addr_length)

Transmit data over the I2C interface.

*data*: the payload to send over the I2C interface.

*i2c_addr*: The I2C address of the slave device with which to communicate.

*int_addr*: The internal address (internal to the device) at which to write data.

*int_addr_length*: The internal address length.

**Return**: Nothing.


-----------------------------
## scan()

Scan I2C bus and return detected slave device addresses.

**Return**: bytearray of I2C addresses.

*Return type*: bytearray.


-----------------------------
## Example

```python
import time

from octowire.i2c import I2C

# 128 bytes page
page_size = 0x80

# I2C slave address
slave_addr = 0x50

# I2C slave internal address
mem_addr = 0x00

# I2C baudrate (400kHz)
i2c_baudrate = 400000

# Slave internal address length (2 bytes)
int_addr_length = 0x02


# Manual connection
s_octowire = serial.Serial(port="/dev/ttyACM0", baudrate=7372800, timeout=1)

# Automatic connection
s_octowire = detect_and_connect()

if s_octowire is not None:
    # Set and configure I2C interface
    i2c_interface = I2C(serial_instance=s_octowire, bus_id=I2C.BUS_0)
    i2c_interface.configure(baudrate=i2c_baudrate)

    try:

        # Scan for I2C slave devices
        slave_devices = i2c_interface.scan()
        for device_addr in slave_devices:
            print("Device detected: {}".format(device_addr))

        # Write at the address '0x00' of the I2C flash device
        i2c_interface.transmit(data="A", i2c_addr=slave_addr, int_addr=mem_addr, int_addr_length=int_addr_length)
    
        # Read one byte from the I2C slave flash device
        resp = i2c_interface.receive(size=1, i2c_addr=slave_addr, int_addr=mem_addr, int_addr_length=int_addr_length)
        print("Read byte: {}".format(resp))

    except (Exception, ValueError) as err:
        Logger().handle(err, Logger.ERROR)
```