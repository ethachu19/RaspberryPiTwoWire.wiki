### void Wire.begin() (See [Wire.begin()](https://www.arduino.cc/en/Reference/WireBegin))
This initializes the array to new values. It isn't necessary to call, but is highly recommended.
#### Parameters
None
#### Returns
None

### void Wire.beginTransmission(int addr) (See [Wire.beginTransmission(address)](https://www.arduino.cc/en/Reference/WireBeginTransmission))
This starts a transmission of data to the specified address.
<br>
#### Parameters
int addr - the 7 bit address of the device to be sent to
#### Returns
None

### void Wire.write(char[] data, int length) (See [Wire.write(data, length)](https://www.arduino.cc/en/Reference/WireWrite))
This writes a set of data to a buffer that will be sent to the device later.
<br>
#### Parameters
char[] data - data to be sent<br>
int length - length of the data
#### Returns
None

### void Wire.write(char data) (See [Wire.write(data)](https://www.arduino.cc/en/Reference/WireWrite))
This writes a single byte of data to the buffer that will be sent to the device later.
<br>
#### Parameters
char data - byte to be sent
#### Returns
None

### int Wire.endTransmission() (See [Wire.endTransmission()](https://www.arduino.cc/en/Reference/WireEndTransmission))
Ends transmission started by Wire.beginTransmission and Wire.write. It writes the data in the buffer to the device and gets ready for the next call.
<br>
#### Parameters
None
#### Returns
int, which indicates the error, if any, of the transmission<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - No error<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - Data was too long to fit in the buffer<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 - Received NACK on transmit of address, failed to find device<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 - Received NACK on transmit of data, failed to write to device<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4 - Other error such as failed to acquire bus

### int Wire.requestFrom(int addr, int length) (See [Wire.requestFrom(address, quantity)](https://www.arduino.cc/en/Reference/WireRequestFrom)
Requests and reads in a specified number of bytes from I2C device
<br>
#### Parameters
int addr - the 7 bit address of device to be read from <br>
int length - number of bytes to request from device
#### Returns
int, which indicates the number of bytes actually returned from the device

### char Wire.read() (See [Wire.read()](https://www.arduino.cc/en/Reference/WireRead))
Reads the next byte in the buffer created by Wire.requestFrom(address, length).
<br>
#### Parameters
None
#### Returns
char, which represents the next byte in the buffer