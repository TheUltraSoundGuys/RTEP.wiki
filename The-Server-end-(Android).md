The plot is updated every 5 samples so as to avoid the using the Android system timer the is because Android, unlike Linux, do not directly provide a precise timer API to maintain synchronisation throughout the system. The updated position of the GUI objects are calculated, and if the ball strikes an upper or lower boundary of the GUI, the goal() signal is emitted to the refreshscore() slot where the score is updated accordingly.

Sequence diagram of server communication. 

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/serverendSequence.png)