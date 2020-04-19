### MainWindow()

The QGraphics module is used extensively by the MainWindow class, to generate the game GUI and populate it with objects, as well as refreshing them based on incoming EMG signals.

The GUI window height/width is defined as marginally smaller than the screen height/width (inputs to the MainWindow() function). The paddles are QGraphicsRectItem objects of equal sizes (CPU green and Player blue), while the ball is a QGraphicsEllipseItem object, all of which are added to a QGraphicsScene() object with the **additem()** function. Their initial positions within the GUI are defined using the **setPos()** function.

The **goal()** signal is connected to the **refreshScore()** slot.

### receive()
While the instance of QUdpSocket has pending datagrams, 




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