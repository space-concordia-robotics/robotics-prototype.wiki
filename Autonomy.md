# Package List
Autonomy is handled by 5 main packages:

- Zed_wrapper
  - Contains the launch file for the ZED2 camera
  - Contains the URDF file describing the links and joints of the ZED2 camera
- Ouster-ros
  - Contains the launch file for the LIDAR
    - Topics used for autonomy are /scan and /points
- Slam_toolbox
  - Runs SLAM based on the LIDAR 2D laser scan – subscribes to /scan and publishes to /map
    - To use, run online_async_launch.py
- Gps
  - Contains gpsPublisherNode which publishes gps data
- Beep_autonomy
  - Contains autonomy launch file, rover model for rviz and autonomy config files
    - Rover model described by rover_description.urdf
    - Runs autonomy using display.launch.py
      - Runs 3 nodes that perform localization using parameters from ekf.yaml
      - Runs Nav2 autonomy nodes based on parameters in nav2_params_no_map.yaml

# Setting up LIDAR:
There is the lidar_script.sh but after reviewing the documentation, it is currently 
setup as link-local only as per the directions [here](https://static.ouster.dev/sensor-docs/image_route1/image_route3/networking_guide_3.x/networking_guide.html#linux) in a USB ethernet adapter.

Note **if you are using lidar_script.sh** NOTE: BEFORE PERFORMING STEP 1, MAKE SURE THE SCRIPT IS ACTING ON THE INTERFACE THAT THE LIDAR IS PLUGGED INTO, AND NOT THE ANTENNA!!! THIS CAN BE DONE BY UNPLUGGING AND REPLUGGING THE LIDAR AND DOING ip addr show. ONCE THIS IS DETERMINED, uNPLUG LIDaR BEFORE RUNNING SCRIPT

# Running SLAM on the Rover
Start in `lidar-connection-624` branch, and run `ros2 launch beep_autonomy video.launch.py`
The configuration for SLAM is in /robot/rospackages/src/beep_autonomy/config/slam.yaml.
As is currently committed to the branch it uses `pointcloud_to_laserscan_node` to 
convert the PointCloud2 messages from the lidar into a LaserScan for SLAM.

Then, start up `rviz2` 

# Running the Simulation [Not finished]
In the `rostwo-lidar-610` branch, compile the code:
- `cd robot/rospackages`
- `colcon build --packages-skip arm_controller absenc_interface`
- `ros2 launch beep_autonomy display.launch.py`
- In another terminal: `ros2 launch slam_toolbox online_async_launch.py`
- In a third terminal: `rviz2`

Within the rviz2 window, make sure to show the following 


