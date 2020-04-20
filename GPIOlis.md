## interrupt2()
This global function uses an instance of the mutex class, which is a synchronization primitive that can be used to protect shared data from being simultaneously accessed by multiple threads. The calling thread owns the mutex from the time that it successfully calls **lock() until it calls **unlock()**. While the thread owns the mutex, the gpipinterrupt variable as a flag is set to 1, which will trigger reading from ads.


## Class: GPIOlis
This is the principle class controlling the threading and interrupt functions of the ads1115 driver. It works on an instance of the ads1115 to perform these functions.

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/class_g_p_i_olis__coll__graph.png)



### GPIOlis()
Initializes a counter variable, and creates an instance of the ads1115 class

## interrupt()
This function increments the counter variable in order to track the number of conversions. The value of gpipinterrupt is reset to 0, the ads1115::readsig() function executed to read a new a voltage result conversion and then to emit through the readyread(voltage) signal.

## run()
This function utilizes the **wiringPiSetup()** and **wiringPiISR()** functions to establish an I2C connection with the ads1115 device. The flag variable is set to 0 in the case of an unstable connection. If the value of flag remains 1, and the value of gpipinterrupt are both 1, the **interrupt()** function is utilized before waiting for the next interrupt.

## quit()
This function executes the endads() function of the ads1115 class to stop conversion, before deleting the instance of the class and exits the thread's event loop.

## Members:
- Public
  - GPIOlis(Qobject *parent = 0)
  - ~GPIOlis()
  - void interrupt(void)
  - int count
  - void quit()
- Private
  - ads1115 *ads1 (*ads2, *ads3, *ads4 if required, up to 4 maximum for ads1115 )
- Protected
  - void run()
- Signals
  - void ready()
  - void readready(float voltage)
