This section provides a brief and simplistic description of how flow of events that occur during game-play, considering the RPi-end and Server-end separately

- RPi-end

When an interrupt is triggered, the ready() signal is sent to the ads1115, the signal processed through the readsig() function, and sent to the window class through the readyread() signal. The EMG signal is then processed using datapros() before transmitting via the UDP (bound ip and port). The Window destructor triggers the quit() function of the GPIOlis class which in turn triggers the endads() function of the ads1115 class, and exits the current thread. The plotrefresh() function updates the data every 20ms and re-plots accordingly.

- Server-end

Instead of refreshing every 20ms, the plot is updated every 5 samples so as to avoid the C timer (as a result of the Android system poll time). The updated position of the GUI objects are calculated, and if the ball strikes an upper or lower boundary of the GUI, the goal() signal is emitted to the refreshscore() slot where the score is updated accordingly.

