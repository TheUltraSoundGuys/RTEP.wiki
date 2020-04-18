A diagram displaying the circuitry used for this project. The circuitry consists of 8 single-ended inputs. Two of these inputs feed into a differential amplifier to give a total of 4 differential signals. These differential signals are offset to prevent voltage clipping via the use of the reference pin on the amplifiers and a volatge devider- buffer circuit to generate the reference voltage. The 4 amplified, offset, differential signals then passed into 4 seperate ADC's, each with there own i2c address. The digitised signals are then passed to the SDA line and into the SDA pin of the RPi.

This page presents a image of the PCB schematic of the circuit diagram. The design was created on **Pspice**.

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/schematic.png)

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/pcbtop.png)


![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/pcbbottom.png)

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/pcbAmpTop.png)
![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/pcbAmpBot.png)