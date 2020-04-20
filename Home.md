
# ![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/Logo2.png) Project Brief

The group has designed a novel gaming platform where your muscle signals are employed as a control signal to a simple pong game. We read in EMG signals, amplify them, digitise them, filter them, smooth them and finally send them to control your game, all in real time!


![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/project.png)
Above is a simplified flow diagram of the system.

## EMG Measurement

Here we provide a description of the methods that should be employed in measuring user EMG. Standard Ag/AgCl electrodes should be place approximately 20cm apart on the chosen muscle(s). In our case, measuring 4 channels, this required a pair of electrodes on each bicep and a pair on each tricep, with a further electrode attached to the ankle to act as ground (9 total). For a 2 channel approach, any 2 pairs of electrodes may be discounted, leaving 5 total.

In light of the recent Covid-19 outbreak, the hardware components of this project remain incomplete and as such sample EMG data was instead obtained using a [USB-DUX](https://www.linux-usb-daq.co.uk/order2/) and bioamplifier for software testing purposes. The acquired EMG data has been deposited in Gitlab, and can be found through the link below, along with an example Python script for filtering and plotting.

[Sample Data](https://gitlab.com/HenryCowan/rte-emg-signals/-/tree/master)

Had the hardware components been completed, these signals would be sent through a two stage amplifier, the first a differential stage and the second a gain stage. The output from the amplifier is sent to an ADC (ADS1115) and passed to a Raspberry Pi via the I2C bus protocol for post-processing and game connection. Using the sample EMG data, the amplification stage was subverted, applying directly to the ADC component.
  
###  Project [contributors](https://github.com/TheUltraSoundGuys/RTEP/graphs/contributors) 

## Contribution
* **Henry Cowan:**
 
1. _Circuit Design_
1. _Schematic Draw-up_
1. _PCB Design and Construction_
1. _Component Selection_
1. _Hardware Documentation_
1. _Wiki Page (Hardware)_
1. _EMG Signal Gitlab Repo_
1. _General Github maintenance_

* **Zonghan Gan**: 

1. _Data Processing_
1. _UDP Transmission_
1. _ADC Driver_
1. _GPIO Interrupt System_
1. _Android Server_
1. _The Game_

* **Finlay Nelson**:

1. _Software Documentation_
1. _EMG Test Signal Recording_
1. _Social Media Presence_
1. _Github Maintenance_
1. __Wiki Page (Software)__