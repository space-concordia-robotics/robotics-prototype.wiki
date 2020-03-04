# Intro

[Robot Web Tools](http://robotwebtools.org/) is a collection of tools which allow ROS to link to a webpage. Three main tools are currently used in the rover.

In our competitions we operate under the expectation that we will not have internet access. As such, all web libraries must be downloaded and linked to from the repo rather than from external web pages.

NOTE 1: The `cdn.robotwebtools` domain doesn't work anymore, so many pieces of example code online will fail due to references to it. The files can be found at `static.robotwebtools` instead. For testing Robot Web Tools with an internet connection, references to the libraries must therefore replace `cdn` with `static`. For testing without internet, the files should be downloaded. As such, new libraries should be placed in `static/js/roslibjs`.

NOTE 2: The following packages require `venv` to be deactivated, otherwise I get strange errors: rosbridge_server, joint_state_publisher, tf2_web_republisher

## Rosbridge Websocket
This is the glue that holds everything together. The package has a launch file that hosts a ROS websockets server which then lets you connect to ROS from a webpage.

## roslibjs
This is a javascript library used to link ROS to a webpage using javascript. It lets you pub/sub to topics and such.

### Custom Message Types
If you want to create new message types for the rover, you'll need to do all of the following to get it to work right:
1) Create the `.msg` file in the `/msg` folder in your custom package
2) In `CMakeLists.txt` put the message file in `add_message_files()`, if this is the first time you're adding a message (custom or otherwise) to this package it's better to follow a tutorial on ros.org
3) In ros js files specify 'messageType: packageName/messageTypeName' where packageName is something like `mcu_control` and `messageTypeName` is something like `rover_goal`
4) **Make sure that the rover OBC has the custom messages on it too and that the package is built**. In practice this means sharing internet with the OBC, switching to the branch you're working on, pulling the latest version from github, then running `catkin_make` in `/rospackages`. After that either source setup.bash or just reboot the OBC to reset network settings since you probably need to do that now anyway

## Web Video Server
This is used for subscribing to camera data published through ROS. It can be used to display still images or live feeds.

## ros3djs
This is used for displaying URDFs in the webpage.

In order to visualize a URDF in a webpage, you need to host its meshes in an HTTP server. As such, the Flask app needs to host the mesh files and the javascript needs to reference the URL that Flask associates the files to. The meshes are in a subdirectory of `rospackages`, but since that's not a subdirectory of `basestation` we needed to find a workaround with Flask. Here's some further reading:
https://github.com/RobotWebTools/roslibjs/issues/226
https://answers.ros.org/question/175164/cannot-load-mesh-marker-in-ros3djs/
https://answers.ros.org/question/61479/adding-robot_description-to-parameter-server/

A new ROS launch file simplifies the process of setting up URDFs in the GUI. If you want to have more control and information about the outputs of the different nodes, you can run the following sequence of commands in separate terminals instead. They're based on [this link] (http://wiki.ros.org/ros3djs/Tutorials/VisualizingAURDF):
1) `roslaunch <basic urdf launch file>`
2) `rosrun robot_state_publisher robot_state_publisher`
3) `rosparam set use_gui true`
4) `deactivate` and then `rosrun joint_state_publisher joint_state_publisher`
5) `deactivate` and then `rosrun tf2_web_republisher tf2_web_republisher`
6) `deactivate` and then `roslaunch rosbridge_server rosbridge_websocket.launch`
7) Go to the `basestation` folder and then `./app.py`

Also, tf2_web_republisher will give errors if you try loading the page before the robot's joint states are being published. This means either the joint_state_publisher or the node publishing JointStates on the rover must be running before you open the GUI.