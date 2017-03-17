This page describes how to install our DJI ROS SDK framework on your machine. This procedure requires two computers: an ordinary laptop (desktop) and an on-board computer.

## DJI ROS SDK

If you have already have [ROS installed](http://wiki.ros.org/indigo/Installation/Ubuntu) on your system, please skip Steps 1 and 2 of this tutorial. In the following, we demonstrate the installation using [ROS Indigo](http://wiki.ros.org/indigo). The same procedure is applicable to newer releases.

1. Install and initialize ROS Indigo, additional ROS packages, and catkin-tools:
 ```sh
  $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
   $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
   $ sudo apt-get update
   $ sudo apt-get install ros-indigo-desktop-full ros-indigo-joy python-wstool python-catkin-tools
   $ sudo rosdep init
   $ rosdep update
   $ source /opt/ros/indigo/setup.bash
 ```

2. Initialize catkin workspace:
 ```sh
  $ mkdir -p ~/catkin_ws/src
   $ cd ~/catkin_ws
   $ catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
   $ catkin init  # initialize your catkin workspace
 ```

3. (i) Laptop installation:
 ```sh
  $ git clone https://github.com/ethz-asl/ros_vrpn_client
   $ git clone https://github.com/lrse/ros-keyboard
 ```

   (ii) On-board computer installation:
 ```sh
  $ sudo apt-get install liblapacke-dev
   $ git clone https://github.com/ethz-asl/dji_onboard_sdk_ros
   $ git clone https://github.com/ethz-asl/mav_control_rw -b devel/dji_m100_linear
   $ git clone https://github.com/ethz-asl/catkin_simple.git
   $ git clone https://github.com/inkyusa/rotors_joy_inter_for_m100
   $ git clone https://github.com/ethz-asl/mav_comm.git
   $ git clone https://github.com/ethz-asl/eigen_catkin.git
   $ git clone https://github.com/ethz-asl/ethzasl_msf.git
 ```

4. To build the workspace, run the following command at your catkin workspace root, '~/catkin_ws'
 ```sh
  $ catkin build
 ```

## M100 dynamic system identification

More explanations will be here. SysID example.
```sh
  $ git clone https://github.com/ethz-asl/mav_system_identification -b DJI_M100_sysID
```

## Intel ZR300 visual-inertial sensor driver installation
