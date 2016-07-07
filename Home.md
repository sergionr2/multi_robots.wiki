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
![control loop](https://github.com/sergionr2/multi_robots/blob/master/others/images/archBasic.jpeg)

##Actual implementation

The actual implementation is made of:

* Arduino controlled mobile robots without any position sensor but with a tracking identifier.
* Xbee communication modules, one receiver and one transmitter for each robot.
* A camera to map the environment.
* A PC with ROS to compute the information with the following Node diagram.
* A 2m x 1.5m table to place the robots.

![Workspace](https://github.com/sergionr2/multi_robots/blob/master/others/images/tableDiagram.png)

The camera is placed at 1.8m height from the table to allow a complete view of the environment.

The implemented software architecture follows

![Actual architecture](https://github.com/sergionr2/multi_robots/blob/master/others/images/simpleArc.jpeg)

the color boxes represent the 4 items in the control loop
* **System dynamics** yellow
* **Sensors information** blue
* **Control algorithm** green
* **Control action** red

note that the purple item is a mix of the red and blue ones.

This is just a generic graphic to easily understand the step by step implementation below. The only box that does not represent a ROS node is the Robot box

### Sensor information
For this approach, the sensing process was made in a centralized way, the idea is to emulate a GPS using a camera.

#### Camera calibration and Robot Tracking
To set up the [camera](http://wiki.ros.org/usb_cam) and for camera calibration see [How to Calibrate a Monocular Camera](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration)

The tacking software used is [ar_track_alvar](http://wiki.ros.org/ar_track_alvar)

To change parameters see the [launch file](https://github.com/sergionr2/multi_robots/blob/master/launch/camtrack.launch)
#### Error correction
After calibrating the camera, the measurements must be verified.
Before any measurements a 5.5cm _Alvar tag_ was selected and also all camera parameters, most importantly _focus_ and _camera resolution_ (better resolution, the easiest to map a tag, but lower frame rate).

#####Inputs
The _Alvar tag_ node publish the [AlvarMarkers](http://docs.ros.org/fuerte/api/ar_track_alvar/html/msg/AlvarMarkers.html) messages, but only planar information is needed for this application so only in _x position_, _y position_ and _z angle_ are used.

![taking measurements](https://github.com/sergionr2/multi_robots/blob/master/others/images/table_Measurement.jpg)

You can see the values of each measurement using [rviz](http://wiki.ros.org/rviz) or just with a simple:

``` 
$ rostopic echo /ar_pose_marker 
```

Every 10cm for each axis a measure of position was made.
Measures in meters.

|X position (real)|X position (measured)| Error| 
| :---: | :---: | :---: |
-1.30|-1.450| -0.15
-1.20|-1.330| -0.13
-1.10|-1.210| -0.11
-1.00|-1.100| -0.10
-0.90|-0.990| -0.09
-0.80|-0.880| -0.08
-0.70|-0.760| -0.06
-0.60|-0.650| -0.05
-0.50|-0.537| -0.04
-0.40|-0.423| -0.02
-0.30|-0.314| -0.01
-0.20|-0.214| -0.01
-0.10|-0.106| -0.01
0.00|0.001|0.00
0.10|0.105|0.00
0.20|0.210|0.01
0.30|0.320|0.02
0.40|0.426|0.03
0.50|0.540|0.04
0.60|0.640|0.04
0.70|0.750|0.05
0.80|0.865|0.06
0.90|0.990|0.09
1.00|1.100|0.10

Surprise! there is a 15cm of error in the worst case, unacceptable.


#### GPS
#####Configuration
### Control algorithm
####Visualization and debug
### Control action

### System dynamic


##Examples and deployment
##Algorithms
##Further work
