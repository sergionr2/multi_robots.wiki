# Multi robot platform for experimentation in cooperating control

This based in ROS platform provided some tools to experiment with a simple environment of multiple mobile robots. It helps you debug and implement your cooperative control algorithms with a modular and distributed architecture in real robots.

##Introduction
In the context of cooperative interaction of robots, this project proposes a new design platform for the development and debugging of cooperative control algorithms. This new platform is designed in a modular way. Each module is easily interchangeable and reusable.

ROS was used because of his tools and libraries. It helps to simplify the development of complex behaviors and robust robots logic. Components easily founded by the general public were used, like inexpensive items such as a webcam and Arduino boards.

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

####Inputs
The _Alvar tag_ node publish the [AlvarMarkers](http://docs.ros.org/fuerte/api/ar_track_alvar/html/msg/AlvarMarkers.html) messages, but only planar information is needed for this application so only in _x position_, _y position_ and _z angle_ are used.

![taking measurements](https://github.com/sergionr2/multi_robots/blob/master/others/images/table_Measurement.jpg)

You can see the values of each measurement using [rviz](http://wiki.ros.org/rviz) or just with a simple:

``` 
$ rostopic echo /ar_pose_marker 
```

Every 10cm for each axis a measure of position was made.
Measures in meters.

Surprise! there is a 15cm of error in the worst case, unacceptable.

![Polynomial approximation](https://github.com/sergionr2/multi_robots/blob/master/others/images/aproximation.png)

####Outputs

After a polynomial approximation in each of axes X and Y. The correction were made in the node **corrector** with output are RobotPose messages which contents: id, corrected position and time when the message was sent.
``` 
$ rosmsg show multi_robots/RobotPose 
```
### GPS

What we call **GPS** is the node that receives all the [RobotPose](https://github.com/sergionr2/multi_robots/blob/master/msg/RobotPose.msg) messages from the **Corrector** and sends to each of the **Trajectory Planers** the information as described in this configuration file: [Map](https://github.com/sergionr2/multi_robots/blob/master/maps/README.txt)

The output of GPS are a list of robots and a list of points called obstacles.

## Control action
The messages received from the GPS are computed by a **Trajectory Planner** node and then sent to a **System** node

## Trajectory Planner

The algorithms to controls multiples robots are computed here.

Then the Position and Goal messages are sent to the system.

Each system have the same inputs so they can be easily interchangeable 

## System: Sender

Sender takes the Position and Goal information and send them to an Arduino board by the serial port. 

The Arduino board receives the information and compute a PID to arrive to the desired position.

## System: Virtual Robot

The virtual robot also compute a PID to arrive to the desired position but he feed back is made direct to the GPS inputs so no hardware is needed.
![full archiecture](https://github.com/sergionr2/multi_robots/blob/master/others/images/architecture.jpeg)

##Getting started
To get started the first step is to create a Catkin workspace [tutorial here](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

Then you have to clone this project:

``` 
$ cd ~/catkin_ws/src
$ git clone https://github.com/sergionr2/multi_robots.git
$ cd ~/catkin_ws/
$ catkin_make
$ source devel/setup.bash
```
Now you are ready to turn the examples.

##Examples
Verify always to have sourced the workspace.
``` 
$ source ~/catkin_ws/devel/setup.bash
```
In one terminal run roscore
``` 
$ roscore
```
Open a new terminal and run
``` 
$ roslaunch multi_robots sim.launch
```
Open a new terminal and run
``` 
$ rviz
```
now in rviz to see what is happening add the topic /world and verify that the Fixed Frame in Global options is "World" if not, write it.

![rviz](https://github.com/sergionr2/multi_robots/blob/master/others/images/howTo.png)

if you add the /local_id topics you should change the Fixed Frame in Global options to "Local".

###Experimentation
To run the complete project (camera + robots)
``` 
$ roslaunch multi_robots cam_track.launch &
$ roslaunch multi_robots test.launch
```
It is recommended to read the files.launch in the folder [launch](https://github.com/sergionr2/multi_robots/blob/master/launch) so you can understand the parameters of different nodes.

In Rviz, the Fixed Frame in Global options set to "Local" gives the local information for each robot.