## Setting up
In order to set up these files on a Raspberry Pi, enter the following commands
```bash
cd ~
mkdir RaspberryPiTwoWire
cd RaspberryPiTwoWire
git clone https://github.com/ethachu19/RaspberryPiTwoWire.git
```
This gathers all the files from this repository into the folder. You should copy the Wire files out of this folder into other folders with the projects that use the library.
## Basic Information
- All files will be done in a `while (true)` loop. Remember that Ctrl + C will end the program in the terminal.
- Furthermore, each sensor will have an address of 0x08 and have a register of 0x42.
- Do not forget to change data and addresses and add pullups as needed.
- Place the cpp file with `int main()` within the same folder as Wire.hpp and Wire.a

## Master Write Only
This program does not have any way of receiving data from the device. It establishes a connection with the device and writes one byte.
```c
#include "Wire.hpp" //Includes the Wire library

int main()
{
    Wire.begin(); //Initializes the buffer
    int addr = 0x08; //Address of the I2C device
    while (true)
    {
        Wire.beginTransmission(addr); //Starts transmission of data to addr
        Wire.write(0x42); //Write 0x42 to addr
        Wire.endTransmission(); //Writes out buffer to addr
    }
    return 0;
}
```

## Master Read Write
This code both read and writes to a sensor from register 0x42. It reads 2 bytes and reconstructs an int from it.
```c
#include "Wire.hpp" //Include Wire library
#include <stdio.h> //Standard IO Library for printf

int main()
{
    Wire.begin(); //Start I2C bus
    int addr = 0x08; //Address of I2C bus
    int ret;
    while (true)
    {
        Wire.beginTransmission(addr); //Start transmission of data to addr
        Wire.write(0x42); //Write 0x42 to addr
        Wire.endTransmission(); //Writes buffer to addr and ends transmission
        Wire.requestFrom(addr, 2); //Asks for 2 bytes from addr
        ret = Wire.read();
        ret = (ret << 8) | Wire.read(); //Creates int from 2 bytes (HB LB)
        printf("Data: %d", ret);
    }
    return 0;
}
```
## Arduino Examples
Keep in mind that nearly every Arduino example you find online can be migrated to the Raspberry Pi using this library provided you do a couple of things.
1. Remove all Arduino libraries. <br>
Nearly every library in Arduino uses header files like <Arduino.h> or <WProgram.h> in order to get some basic functions. This needs to be removed in order to use those files.
2. Add the C++ libraries <br>
Almost all programs will need some basic headers like <stdio.h> and <stdlib.h>. Also, add libraries as needed like <algorithm>. Also, the Wire library is "Wire.hpp" not <Wire.h>
3. Replace the Arduino code <br>
Lots of programs in Arduino use basic functions like Serial. Replace those with their C++ equivalents like printf or cout.
4. Add an `int main` <br>
In the *.ino file, add
```c
int main ()
{
    setup();
    for (;;)
        loop();
}
```
## Compiling and Building the program
Given that your cpp file is MyCpp.cpp you should build your program with
```bash
g++ -Wall MyCpp.cpp Wire.a -o run
```
You should run the program by executing
```bash
./run
```