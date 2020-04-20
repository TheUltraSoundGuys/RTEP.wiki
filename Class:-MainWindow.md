The MainWindow class uses the QGraphics module extensively to produce the GUI in which the Pong game is played, including generating and controlling all items contained therein, and controlling UDP transmission.

![](https://github.com/TheUltraSoundGuys/RTEP/blob/master/Images/class_main_window__coll__graph.png)

### MainWindow()
Creates the GUI and objects which populate it. It also binds the QHostAddress and rsPort to allow UDP communication

### ~MainWindow
The class destructor

## refreshScore()
Called in response to the goal() signal, this increments the iScore variable and updates the lcdNumber (scoreboard) to reflect this new score.

### position()
This function adds the current location of the ball in the X and Y directions to it's motion in each direction to define the new position value, similarly for each of the paddles. The function defines a set of bouncing parameters, such that if the new value returns negative, the motion is reversed. If the location in the y-plane is negative, the goal() signal is emitted, updating the score to add a point to the Player. If the ball makes contact with a paddle, in the same was as when the ball reached a boundary, the direction of motion is reversed.

### CpuP1Motion()
This function defines the motion of the CPU paddle and is based on the position and motion of the ball.

### receive()
rsverSocket uses the readDatagram() function to read and convert UDP char as float, passing outval as a parameter. The difference between outval[0] and outval[1] is used to determine the change in position of paddle2 (Player paddle). The value of rfshcount increments each iteration until the value is greater than 5 samples, at which point the function emits the rfsh() signal and resets rfshcount.


## MainWindow Members

**Public**
- explicit MainWindow(int scrnwidth, int scrnheight, QWidget *parent = 0)
- ~MainWindow()
- Ui::MainWindow *ui
- int iscore
- QGraphicsScene *iscene
- QGraphicsRectItem *iP2, *iP1
- QGraphicsEllipseItem *iBall
- QTimer *Timer
- QElapsedTimer timer-measure
- QPointF iBallMotion
- qreal iP2Motion
- qreal iP1Motion
- qreal CpuP1Motion
- int rfshcount = 0

**Slots**
- void refreshScore(int count)
- void Position()
- void receive()

**Signals**
- void goal(int player)
- void rfsh()

**Private**
- QUdpSocket *rsverSocket
- int wdwidth
- int wdheight
- int totalHeight = 350
- int totalWidht = 320