Instead of refreshing every 20ms, the plot is updated every 5 samples so as to avoid the C timer (as a result of the Android system poll time). The updated position of the GUI objects are calculated, and if the ball strikes an upper or lower boundary of the GUI, the goal() signal is emitted to the refreshscore() slot where the score is updated accordingly.

Sequence diagram of server communication. 

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/serverendSequence.png)