## Class: ads1115
The principle class in driving the ads1115. This class makes use of the wiringPi library to form I2C connections, as well as the macros defined in the header file to configure the ADC devices.

### qDebug()
*The qDebug() function is used to obtain a QDebug object to use for writing debugging information. Should an error occur, the QDebug object takes a value to inform of the problem. This is employed throughout the use of the wiringPi library to ensure successful communication.*


### load_config(int config)
This function is necessary as wiringPi doesn't include the stdint library, and this function accounts for that (converting the config command to a binary form). It takes as input the accumulation of the macros from the header file and thus represents the configuration of the ADC.


### ads1115(uchar addr, QObject *parent)
This function takes the I2C address of a device as input (0x48). The **wiringPiI2CSetup()** function uses this specified address to establish connection. The state of the connection is updated in the QDebug() object. The driver macros defined in the header file are used to set the ads1115 config register to the correct configurations. After the 1st conversion is complete, while the elapsed time of the QElapsedTimer object is below 5, all pending events for the calling thread are processed.


### readsig()
The **readsig()** function uses the **wiringPiI2CReadReg16()** function to read from the CONVERT register of the ADC. The read out data is then converted from int32 before conversion to a voltage value. This voltage reading is then emitted through the **readyread()** signal, input to the QDebug object, and returned by the function. 


### endads()
The **endads()** function updates the ADC configuration variable to the end-conversion mode and writes it to the config register itself in order to cease conversion. Failure to update the config register results in an error update to the QDebug object.

**Public**
- explicit ads1115(uchar, QObject *parent = 0)
- int fd
- uchar iicaddr
- void endads()
- float readsig()

**Signals**
- void readyread(float voltage)

