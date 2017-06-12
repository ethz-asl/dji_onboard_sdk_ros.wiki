In this flight, we will command the MAV to fly a smooth trajectory given a set of waypoints in SE3 space. It differs to the [step response](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/First-Autonomous-Flight%3A-Hover-and-Step-Response) flight in that finer goal poses are transmitted to the MAV; implying that we can expect lower accuracy of tracking error between the reference and the state.

For this flight, please follow the procedures below.

1. ssh to your on-board NUC computer and run the launch file:

```
$roslaunch dji_sdk Onboard_exp_with_zr300_rw_indoor_falcon2.launch
```

2. Initialize MSF using ``rqt_copter``.

> **Checkpoint**: The ``world`` and ``state`` tfs from ``rviz`` should be aligned (x-axis pointing forward, y-axis pointing left). This could not be the case due to several reasons, such as inaccurate calibration. If only the yaw (heading) angle is offset, try to change it using the python script ``~/indigo_catkin_ws/src/rovio/src/init_rovio_enu.py``.

3. Run the ``keyboard`` interface node on your ground station computer:

``
$ROS_NAMESPACE=yourMavName rosrun keyboard keyboard
``

4. Add a "service caller" in rqt (plugin ➜ Services ➜ Service caller) and choose `/yourMavName/visualize_path`. Do not call the service yet.

<p align="center"><img src="http://i.imgur.com/9sNQI5t.png" width### ="800"/></p>

(Note: To see the image above in higher resolution, right click and select 'View Image'.)

5. Open ``rviz`` and add a ``visualization_msgs/MarkerArray`` topic with the name ``/yourMavName/waypoint_navigator_polynomial_markers``. Please check that your set-up matches the screenshot below.

(ADD A SCREENSHOT HERE)

6. Call ``yourMavName/visualize_path`` by choosing this service from the drop-down menu in Service Caller and clicking the ``Call`` button (top-right). You should be able to see the planned path in ``rviz``.

7. Turn on the motor in 'A' mode.

8. Switch to 'F' mode.

9. Activate the keyboard input window and type 'b'.

10. Call ``/yourMavName/execute_path`` by choosing this service from the drop-down menu in Service Caller and clicking ``Call``. The MAV should follow the planned path slowly as shown in the video below.

<p align="center"><a href="https://www.youtube.com/watch?v=6i6aE--n5TY&feature=youtu.be
" target="_blank"><img src="http://i.imgur.com/LZIlwb5.png" 
alt="Demonstration video" width="600" border="10"/></a></p>

11. To land, call ``/yourMavName/land`` using the Service Caller.

### Congratulations! You have just finished building your own visual-inertial odometry-aided MAV! ☺
#### Please keep in mind that the platform is dangerous and requires a certain level of safety regulation. Enjoy the flights and be safe!
⇒ Any problems? Have a look at our [Troubleshooting](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Troubleshooting) page.