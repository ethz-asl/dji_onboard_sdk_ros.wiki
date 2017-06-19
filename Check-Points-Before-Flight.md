## DJI Assistant setup
<p align="center"><img src="http://i.imgur.com/zscjz6h.png" width="800" /></p>
Please check autopilot setup whether it sets as shown above.

## Publishing command pose via rqt
![](http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVeTJNZ2JpWGViYlU)
Add description here

## MSF initialization via ROS service call.
After initializing MSF using command below
```
rosservice call /falcon2/pose_sensor_rovio/pose_sensor/initialize_msf_scale 1.0
```
Can you echo odometry topic named ```/falcon2/msf_core/odometry``` ? and visualize it through rviz?
Check whether ```state``` tf moves as you move drone.

## Cautions for using Virtual RC command
The manufacturer provides [guidelines](http://docs.ros.org/indigo/api/dji_sdk_lib/html/classDJI_1_1onboardSDK_1_1VirtualRC.html) for sending Virtual RC commands (i.e., VirtualRC:setControl) since it can cause serious malfunctions when it is improperly used. The figure below explains this.

![](http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVQndfa2NMb3BpR3c)

