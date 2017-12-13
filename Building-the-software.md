### First time build ###
* Make sure you have the catkin_tools installed! To install, follow instructions on the official [site](http://catkin-tools.readthedocs.io/en/latest/installing.html)    
* Be sure to have called devel/setup.bash 
* Run catkin build

In the build, there are some dependencies that are important. Many of the designed modules use custom messages. Therefore, when building the workspace, first, the messages should be build. Also within the messages module, there are some dependencies. Building the code from scratch requires the following sequence of builds:
* catkin build nautonomous_state_msgs
* catkin build nautonomous_msgs
* catkin build

To use the utm converter, a python library needs to be installed. When pip is not installed, install this first. Then, if pip is installed, use pip to install the utm library.
* sudo easy_install pip
* sudo pip install utm

### Following builds ###
When the messages module is build already and is not changed, it is possible to directly call catkin build to build your own code. To build a specific module and safe a lot of time, run catkin build name_of_module. 