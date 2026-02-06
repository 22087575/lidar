# lidar

Quick Setup Guide – SLAM System
1. Purpose
  This system is used to:
    read data from a LiDAR and an IMU,
    estimate the robot’s motion.

2. What You Need
  2.1 Hardware
    Intel UP Squared 6000 (main computer)
    LiDAR sensor (connected via Ethernet)
    IMU (IIM-46230) connected via UART
    Power supply for the computer and sensors
    wifi stick(for distance controll)

  2.2 Software (already installed)
    Ubuntu 20.04
    ROS 2 Foxy
    LiDAR driver(bluesea2)
    IMU driver(not installed)
    Laser odometry package (rf2o)

  2.3 Powering On
    Connect the power supply.
    Turn on the Intel UP Squared.
    Log in to Ubuntu on the maincomputer(username:youss   password:Stage2026)
    log in to ubuntu via ssh(open terminal and type ssh youss@192.168.50.122    password:Stage2026)

3. Preparing the ROS 2 Environment
    Open a terminal and run:
    source /opt/ros/foxy/setup.bash
    source ~/ros2_ws/install/setup.bash

4. Starting Odometry

Start the pose estimation node:
  ros2 launch lidar_bringup lidar_pose_bringup.launch.py record:=false
  This provides robot motion estimates on /odom.

  to see parameters and launcharguments go to: youss@youss-UPN-EHL01:~/lidar_ws/src$ nano lidar_bringup/launch/lidar_pose_bringup.launch.py


9. System Is Working When:
  LiDAR publishes /scan
  Odometry publishes /odom


10. Shutting Down
  Stop all running nodes with Ctrl + C.
  Shut down Ubuntu.
