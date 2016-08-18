




Coordintate Frame: Use http://wiki.ros.org/tf/Tutorials/Introduction%20to%20tf to keep track of the various frames. 

There is a [Single Thread C version of ROS](https://github.com/ros-industrial/cros) that could be useful in restricted environment. 

[MoveIt!](http://moveit.ros.org/robots/) probably already has a model for a robot like ours. 

# Frameworks for our robot

ROS Industrial is an extension of [ROS to industrial environments ](http://rosindustrial.org/), like robot arms. See also the [ROS Industrial message specification](http://wiki.ros.org/Industrial/Industrial_Robot_Driver_Spec).

[ROS Control](http://wiki.ros.org/ros_control) seems like the general framework we should be using.

# Arduino

There is an ROS package [for linking to an Arduino.](http://wiki.ros.org/ros_arduino_bridge) See also [this tutorial](http://wiki.ros.org/rosserial_arduino/Tutorials)

This [ROS Tutorial on controlling an RC Servo](http://wiki.ros.org/rosserial_arduino/Tutorials/Servo%20Controller) is a good example of how to receive ROS messages on an Arduino.

# Installing on Raspberry Pi

[Use these instructions.](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi). However, starting from a fresh Debian Jessie Minimum, we had to:

* Install sudo
* Create the pi user and add it to sudo
* Install lsb-release
* Install dphys-swapfile
* install unzip
* Setup swap
* Reset the package.xml file for the std_msg/diagnostic_msgs package from github ( cut-and-paste ) it was corrupted. 
* Maybe other things. 
