When an interrupt is triggered, the ready() signal is sent to the ads1115, the signal evaluated through the readsig() function, and sent to the window class through the readyread() signal. The EMG signal is then processed using datapros() before transmitting via the UDP (bound ip and port). The Window destructor triggers the quit() function of the GPIOlis class which in turn triggers the endads() function of the ads1115 class, and exits the current thread. The plotrefresh() function updates the data every 20ms and re-plots accordingly.

Sequence diagram of ADC and RPi communication


![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/rpiendSequence.png)