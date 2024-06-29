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
Setting up LIDAR:

Follow directions listed in lidar_script.sh, found in robotics_orin/scripts.

NOTE: BEFORE PERFORMING STEP 1, MAKE SURE THE SCRIPT IS ACTING ON THE INTERFACE THAT THE LIDAR IS PLUGGED INTO, AND NOT THE ANTENNA!!! THIS CAN BE DONE BY UNPLUGGING AND REPLUGGING THE LIDAR AND DOING ip addr show. ONCE THIS IS DETERMINED, uNPLUG LIDaR BEFORE RUNNING SCRIPT


