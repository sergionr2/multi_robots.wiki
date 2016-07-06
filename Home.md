# Multi robot platform for experimentation in cooperating control

This based in ROS platform provided some tools to experiment with a simple environment of multiple mobile robots. It helps you debug and implement your cooperative control algorithms with a modular and distributed architecture in real robots.

##Introduction
//TODO

##Platform architecture
The ROS concept of nodes and messages was used to build a modular platform using ROS nodes as code blocks. This brings flexibility to change or add any code block when needed.
From a dynamic system perspective there are some subjects involved in a control algorithm:

1. System dynamics.
2. Sensors information.
3. Control algorithm.
4. Control action.

So the platform has conceived to easily change any of those items for rich experimentation.

##Actual implementation

The actual implementation is made of:

* Arduino controlled mobile robots without sensors.
* Xbee communication modules, one receiver and one transmitter for each robot.
* A camera to map the environment.
* A PC with ROS to compute the information.

### Sensor information
For this approach, the sensing process was made in a centralized way, the idea is to emulate a GPS using a camera.
[Introduction](http://d3js.org/)
#### Camera calibration
For camera calibration see [Introduction](http://d3js.org/)
#### Error correction
#### GPS
#####Configuration
### Control algorithm
####Visualization and debug
### Control action

### System dynamic


##Examples and deployment
##Algorithms
##Further work
