## Overview

This repository contains a modified version of DJI Onboard SDK ROS (3.2). The purpose of these packages is to allow DJI Micro Aerial Vehicle (MAV) platforms to interface easily with generic frameworks for state estimation and control, thus increasing their usability for practical and research applications.

The features of our system include:

1. Increased Baudrate from 230400 to 921600 bps in order to cope with higher IMU publishing and sending virtual command rates (currently 100Hz, previously 50Hz).

2. Ability to send control command (roll, pitch angles, yaw rate and vertical velocity) directly via serial port to the N1 autopilot (original DJI M100 autopilot) in order to avoid using ROS service calls. Note that ROS services should not be used for continuous command data streams as suggested by [ROS communication patterns](http://wiki.ros.org/ROS/Patterns/Communication). (There are reasons behind this but most importantly it's a blocking call!).

3. IMU and odometry message publishing (via ROS topics) using [ROS standard coordinate system](http://www.ros.org/reps/rep-0103.html) and [REP 105 guidelines](http://www.ros.org/reps/rep-0105.html).

4. Fixes to buffer overflow errors.

5. Several further additions, such as deadzone recovery and auto-trim compensation.


Our framework interfaces with software packages developed by the Autonomous Systems Lab of ETH Zurich, such as:
* [MAV MPC controller](https://github.com/ethz-asl/mav_control_rw/tree/devel/dji_m100_linear)
* [Multi-Sensor Fusion framework](https://github.com/ethz-asl/ethzasl_msf)

**Author**: Inkyu Sa  
**Maintainer**: Inkyu Sa, inkyu.sa@mavt.ethz.ch  
**With contributions by**: Mina Kamel, Raghav Khanna, Marija Popovic, ...  
**Affiliation**: Autonomous Systems Lab, ETH Zurich


## Publications

If you use this work in an academic/research context, please cite the following publication(s):
* I. Sa, M. Kamel, R. Khanna, M. Popovic, J. Nieto and R. Siegwart, **"Dynamic System Identification, and Control for a cost effective open-source VTOL MAV"**, 2017. ([PDF](https://arxiv.org/abs/1701.08623))

```bibtex
@ARTICLE{2017M100Ctrl,
          author = {{Sa}, I. and {Kamel}, M. and {Khanna}, R. and {Popovic}, M. and {Nieto}, J. {Siegwart}, R.},
          title = "{Dynamic System Identification, and Control for a cost effective open-source VTOL MAV}",
          archivePrefix = "arXiv",
          eprint = {1701.08623},
          primaryClass = "cs.RO",
          keywords = {Computer Science - Robotics},
          year = 2017,
          month = Jan
}
```

We would be very happy and are looking forward to hearing about your experiences with our modified SDK. We hope it helps you somehow!