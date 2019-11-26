
# November 2019 Notes

The best option for a stepper controller seems to be [SyntheOS G2](https://github.com/synthetos/g2), which is actively developed and has 6th order jerk control. However, it is challenging to configure and run. 

GRBL and [Mega-GRBL](https://github.com/gnea/grbl-Mega) much easier to configure, since GRBL can be uploaded to an Arduino in the Arduino IDE. However, it will only handle 3 axes, so we'd need two of them, and they won't be fully synchronized. 


[This guy built a robot arm](https://www.jesseweisberg.com/moveo-with-ros/) using an Arduino, RAMPS and the AccelStepper library. See the [Arduino Sketch](https://github.com/jesseweisberg/moveo_ros/blob/master/moveo_moveit/moveo_moveit_arduino/moveo_moveit_arduino.ino) for an example. 




