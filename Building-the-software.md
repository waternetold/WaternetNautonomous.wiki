### First time build ###
* Make sure you have the catkin_tools installed! To install, follow instructions on the official [site](http://catkin-tools.readthedocs.io/en/latest/installing.html)    
* Be sure to have called devel/setup.bash 
* Run catkin build

### Missing header files or libraries ###
Most problems with missing header files or libraries can be resolved using the apt command
 
`sudo apt install ros-kinetic-<package-name>`

`<package-name>` can be:
* rosbridge-suite
* rosapi
* gps-common
* razor-imu-9dof
* robot-pose-ekf
* map-server
* move-base


