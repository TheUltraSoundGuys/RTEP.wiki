Here is flowchart representing the different stages of the hardware along with a description of each stage's significance.

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/flowchart.png)

1. Ag/AgCl NuPrep electrodes for initial EMG detection [buy here](https://www.pulsemedical.co.uk/store/ECG-Electrode-SP-50-50mm-Round-Paper-Long-Term-Monitoring-50pcs-p69735834).

1. The diode's purpose is to 'short' any large voltages (often generated from static electricity) to avoid damage to the amplifiers.

1. The amplifier's (INA126) primary purpose is to provide a differential signal from two single-ended signals and remove any common noise. With an appropriate resistor choice, a gain can also be introduced - for our purposes a default unity gain was applied by leaving the optional gain resistor out (see nopop in [PCB schematic](https://github.com/TheUltraSoundGuys/RTEP/wiki/PCB-Schematic)).

1. The high-pass filter has a low cut-off frequency of <1Hz and is to reduce DC offset from electrodes and baseline drift before digitisation (this enables the full range of the ADC to be utilised with the actual EMG signal).

1. The ADC (ADS1115) digitises the signal at a user specified rate of 860 samples per second (see our driver (here)[https://github.com/TheUltraSoundGuys/RTEP/tree/master/Rpi_end/Ads1115ContinousDriver]. The ADC also has an inbuilt PGA which was set to a gain of 8. The ADC outputs data in i2c so an SDA and SCL line are connected to the RPi (7) via two 10K pull-up resistors (6). The Rpi also connects via a GPIO pin to the alert/rdy pin of the ADC to allow interrupt driven sampling.

8. The Rpi outputs a supply voltage of 3.3V. This was the supply to the ADC (5) and amplifier (3). A reference voltage was also created at Vs/2 using a voltage divider and following buffer amplifier (TL071). This reference was so that the differential EMG signal would be oscillating around Vs/2, rather than 0v - meaning that the negative element of the EMG would be retained rather than clipped.

1. As the differential, offset, filtered, digitised EMG reached the RPi it was further filtered (digital highpass, and mains filter) and time smoothed (5 samples) and transmitted into the void using UDP where it could then be recieved by an Android device (10) of the Rpi (7) itself. See the [software flowchart](https://github.com/TheUltraSoundGuys/RTEP/wiki/Software-Signal-Flowchart) for a more detailed description of these steps. 