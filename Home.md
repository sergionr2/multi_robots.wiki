# Multi robot platform for experimentation in cooperating control

This based in ROS platform provided some tools to experiment with a simple environment of multiple mobile robots. It helps you debug and implement your cooperative control algorithms with a modular and distributed architecture in real robots.

##Introduction
//TODO
##Prerequisites 
Whoever you are, I hope that you: 
* Are a bit familiar with [ROS](http://wiki.ros.org/ROS/Tutorials).
* Have a little programming experience already.
* Have a little experience with [Arduino](https://www.arduino.cc/en/Guide/HomePage) or any other hardware platform.
* Want to make useful cooperating control experiments.

##Platform architecture
The ROS concept of nodes and messages was used to build a modular platform using ROS nodes as code blocks. This brings flexibility to change or add any code block when needed.
From a dynamic system perspective there are some subjects involved in a control algorithm:

1. System dynamics.
2. Sensors information.
3. Control algorithm.
4. Control action.

So the platform has conceived to easily change or add any of those items for rich experimentation and further development.

##Actual implementation

The actual implementation is made of:

* Arduino controlled mobile robots without sensors.
* Xbee communication modules, one receiver and one transmitter for each robot.
* A camera to map the environment.
* A PC with ROS to compute the information with the following Node diagram.

![Actual architecture](here)

### Sensor information
For this approach, the sensing process was made in a centralized way, the idea is to emulate a GPS using a camera.

#### Camera calibration and Robot Tracking
To set up the [camera](http://wiki.ros.org/usb_cam) and for camera calibration see: [How to Calibrate a Monocular Camera](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration)

The tacking software used is [Alvar](http://wiki.ros.org/ar_track_alvar)

To change parameters see the [launch file](http://wiki.ros.org/ar_track_alvar)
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
