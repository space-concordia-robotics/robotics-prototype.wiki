# Prerequisites
* PC running Ubuntu with ROS installed (Ubuntu 18.04 is expected to be used in this repository, but any version that supports ROS and the teleop_twist_joy will work)
* Install teleop_twist_joy with `sudo apt-get install ros-melodic-teleop-twist-joy` (replacing the "melodic" with whatever distribtuion of ROS you are using)
* Proper network connection to ROS master on the OBC of the rover, with CommsNode running to listen for Twist Commands.
* Supported gamepad connected to PC
  * PS3 controllers has been used so far, you can pair them wirelessly to an Ubuntu machine by opening bluetooth settings and plugging it in via USB. This should open a window prompting you to pair with the controller. After pairing you should be able to connect the controller to your PC wirelessly. 
* The main board is activated from the OBC.

# Running teleop_twist_joy for the rover
Currently the commit that added the launch and configuration files for teleop joystick controls are on the [comms-master-0](https://github.com/space-concordia-robotics/robotics-prototype/commit/74efc83ac7a93865e60bd1e0438de3400a29efcc) branch. Please ensure that you are on a branch with that commit before continuing.

Run `roslaunch mcu_control joy-node-twist.launch`. Assuming that this runs without any errors, you should be able to use your connected controller to operate the rover's mobile platform.