## Class window
This class is primarily responsible with the generation and updating of the game's GUI window. It generates the paddles, ball, scoreboard, etc. and updates these objects based on the incoming EMG data.

1. Three data buffers are generated each for the x and y data points
2. Two instances of QwtPlotCurve and QwtPlot are generated.
3. 





hp1.setup(); A highpass Butterworth IIR filter is defined with a cut-off frequency of 2Hz, and sampling rate of 860Hz

fl; Open a file for logging filtered, original, and power-time-smoothed data

rftimer; An instance of QTimer, set to refresh every 20 seconds.

sdersc; An instance of QUdpSocket which binds the host ip address with sderport.

gpiolis1; An instance of GPIOlis().