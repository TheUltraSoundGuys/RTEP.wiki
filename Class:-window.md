## Class window
This class is primarily responsible with the generation and updating of the game's GUI window. It generates the paddles, ball, scoreboard, etc. and updates these objects based on the incoming EMG data.

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/class_window__coll__graph.png)

### Window(QWidget *parent)
This function instantiates the GUI objects and data variables:
- Buffers for the time and EMG data (raw, filtered, and power-time-smoothed)
- Creates and attaches instances of QwtPlotCurve and QwtPlot, populating them with 5 samples of the data buffers.
- Creates a Butterworth IIR filter (cut-off frequency 2Hz, and sampling rate 860Hz).
- Creates 3 files in which to store log data from each data buffer.
- Initializes the ads1115 through binding of the host ip address and sderprt

### ~Window()
The Window destructor. This deletes all instantiated members and closes the write files.

### datapros(float inval)
inVal1, inVal2, and inVal3 store the raw input value, the filtered result, and the time-smoothed power signal respectively. The **memmove()** function then shifts the x and y buffer values, appending the appropriate inVal to the buffer. The inVal data is saved to the appropriate log file. UDP is then employed to send the data set and control the game

### plotrefresh()
This class uses 5 values (plotDataSize) of the xData1 and yData1 buffers, to populate curve1 and curve2 (instances of QwtPlotCurve). These curves then populate plot1 and plot2 (instances of QwtPlot).

## Members
- Public
  - QUdpSocket *sdersc
  - explicit Window(QWidget *parent = 0)
  - ~Window()
  - GPIOlis *gpiolis1
  - QTimer *rftimer
- Slots
  - void datapros(float)
  - void plotrefresh()
- Private
  - QwtPlot *plot1
  - QwtPlotCurve *curve1
  - QwtPlot *plot2
  - QwtPlotCurve *curve2
  - QHBoxLayout *hLayout
  - static const int plotDataSize = 5
  - double xData1[plotDataSize]
  - double yData1[plotDataSize]
  - double xData2[plotDataSize]
  - double yData2[plotDataSize]
  - double xData3[plotDataSize]
  - double yData3[plotDataSize]
  - double sumpower
  - int count