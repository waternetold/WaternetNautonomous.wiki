The software running on the Jetson is easily portable to be used on a laptop. This can be very handy for when the Jetson is not available to use for a test.

### Steps to use a laptop with the nautonomous software
* Make sure the laptop is running on Ubuntu 16.04 and has ROS installed (instructions for installing ROS can be found [here](https://github.com/waternet/WaternetNautonomous/wiki/Preparing-a-new-Jetson-TX2#installing-ros)
* Set up the Udev rules as described [here](https://github.com/waternet/WaternetNautonomous/wiki/Udev-rules) 
* Checkout the software from git as described [here](https://github.com/waternet/WaternetNautonomous/wiki/How-to-checkout-from-git)
* Build the software as described [here](https://github.com/waternet/WaternetNautonomous/wiki/Building-the-software)
* Connect the sensors/actuators to the laptop the same way they would be connected to the Jetson (i.e. IMU in USB3 etc)
* Connect to the VPN with the same .ovpn file the replaced Jetson used, as described in [these](https://github.com/waternet/WaternetNautonomous/wiki/Setting-up-a-connection-with-the-VPN) instructions. Make sure the Jetson it replaces is powered off, to prevent conflicts.
* Make sure the laptop isn't in energy-saving mode when used on a battery, and change the setting where it will go in sleep mode when the lid is closed.
* Launch the software!
