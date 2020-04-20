
# ![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/Logo2.png) Project Brief

The group has designed a novel gaming platform where your muscle signals are employed as a control signal to a simple pong game. We read in EMG signals, amplify them, digitise them, filter them, smooth them and finally send them to control your game, all in real-time!


![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/project.png)
Above is a simplified flow diagram of the system.

## EMG Measurement

Here we provide a description of the methods that should be employed in measuring user EMG. Standard Ag/AgCl electrodes should be place approximately 20cm apart on the chosen muscle(s). In our case, measuring 4 channels, this required a pair of electrodes on each bicep and a pair on each tricep, with a further electrode attached to the ankle to act as ground (9 total). For a 2 channel approach, any 2 pairs of electrodes may be discounted, leaving 5 total.

In light of the recent Covid-19 outbreak, the hardware components of this project remain incomplete and as such sample EMG data was instead obtained using a [USB-DUX](https://www.linux-usb-daq.co.uk/order2/) and bioamplifier for software testing purposes. The acquired EMG data has been deposited in Gitlab, and can be found through the link below, along with an example Python script for filtering and plotting.

[Sample Data](https://gitlab.com/HenryCowan/rte-emg-signals/-/tree/master)

Had the hardware components been completed, these signals would be sent through a two stage amplifier, the first a differential stage and the second a gain stage. The output from the amplifier is sent to an ADC (ADS1115) and passed to a Raspberry Pi via the I2C bus protocol for post-processing and game connection. Using the sample EMG data, the amplification stage was subverted, applying directly to the ADC component.
  
###  Project [contributors](https://github.com/TheUltraSoundGuys/RTEP/graphs/contributors) 
## Primary Contributions

- Henry Cowan
  - Circuit Design
  - PCB Design & Construction
  - Component Selection
  - Hardware Documentation
  - Wiki Page (Hardware)
  - EMG Signal Gitlab Repo
  - General Github Maintenance
  - 'TheUltraSoundGuys' commits and contributions

- Zonghan Gan
  - Data Processing
  - UDP Transmission
  - ADC driver
  - GPIO Interrupt System
  - Android Server
  - The Game

- Finlay Nelson
  - Software Documentation
  - EMG Test Signal Recording
  - Social Media Presence
  - Github Maintenance
  - Wiki Page (Software)