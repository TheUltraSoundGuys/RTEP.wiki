This page is a follow-on from the [hardware flowchart](https://github.com/TheUltraSoundGuys/RTEP/wiki/Signal-Flowchart) and outlines the various steps in the software and signal processing. 

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/flowchart_software.png)

1. The sampling rate of the ADC is set to 860 Hz and data is read (11), both using our custom [ADS1115 driver](https://github.com/TheUltraSoundGuys/RTEP/tree/master/Rpi_end/Ads1115ContinousDriver). The data acquisition is driven by interrupt. The ADS1115 chip is set to continuous mode, and the comparator set to give an 8us interrupt from the Alert pin for conversion ready. The alert is connected to a GPIO pin of the RaspberryPi, and a separate thread has been created to monitor. Once an interrupt is detected, the thread will awake the main program to read the data.

1. The 'raw' EMG (already analog high-passed) is fed through a digital high-pass IIR - filter (Butterworth) with a cut-off frequency of 2Hz (12). This is to reduce undesirable motion artefacts yet retain some useful low frequencies for optimal game-play. 

1. The digital-high passed data is then squared and time smoothed to give a power-time-smoothed signal (13) - a processing method commonly used with EMG processing to obtain a less erratic signal (important for smooth game-play). The time smoothing averages over five samples. 

1. The smoothed, filtered data is plotted alongside the raw data for a visual comparison using a variation of [Bernd Porr's real time plotting script](https://github.com/berndporr/qwt-example) (15). 

1. The smoothed, filtered data is then transmitted via UDP to a given IP address in the form of char (14).

1. The receiver, which is either a PC, another RaspberryPi (7), or an Android device (10), then receives the signal and uses it as a control to our pong game. The IP address of the sender and receiver must be customised to match your RaspberryPi and server in the code of both the Rpi end and server end. To install the game on phone, the QT for android environment can be set up and the app installed to an android phone in USB testing mode. Then the app can run individually on a phone to receive EMG input and play the game. Alternatively, the game can also be played on a PC. Instructions on the game set-up are found [here](https://github.com/TheUltraSoundGuys/RTEP/tree/master/Server_end/Server%20Pong%20GUI-all%20together).

