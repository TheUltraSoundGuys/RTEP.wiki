The Android (server) software, is created using QT for android. This software receives the UDP data and uses it to control a Pong GUI game.

The updated position of the GUI objects are calculated, and if the ball strikes an upper or lower boundary of the GUI, the goal() signal is emitted to the refreshscore() slot where the score is updated accordingly. The plot is updated every 5 samples so as to avoid the using the Android system timer because Android, unlike Linux, does not directly provide a precise timer API to maintain synchronization throughout the system. 

Sequence diagram of server communication. 

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/serverendSequence.png)