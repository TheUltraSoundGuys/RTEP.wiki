A chart presenting the steps of the hardware interface and outline of each steps significance.

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/flowchart.png)

1. Ag/AgCl NuPrep electrodes for initial EMG detection [buy here](https://www.pulsemedical.co.uk/store/ECG-Electrode-SP-50-50mm-Round-Paper-Long-Term-Monitoring-50pcs-p69735834).

1. The diode's purpose is to short any large voltages (often generated from static electricity) to avoid these voltages from damaging the amplifiers.

1. The amplifier's (INA126) primary purpose is to provide a differential signal from two single-ended signals and remove and common noise via CMR. With appropriate resistor choice a gain can also be introduced. For our purposes a default unity gain was applied by leaving the optional gain resistor out (see nopop in [PCB schematic](https://github.com/TheUltraSoundGuys/RTEP/wiki/PCB-Schematic)).

1. The highpass filter has a low cut-off frequency of around 0.03Hz and is to reduce DC offset and baseline drift before digitisation (this enables the full range of the ADC to be utilised with the actual EMG signal).
1. 

 