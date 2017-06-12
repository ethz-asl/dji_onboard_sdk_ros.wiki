For your first autonomous flight, please follow the procedures exactly as described below.

1. ssh to your on-board NUC computer and run the launch file:

``
$roslaunch dji_sdk Onboard_exp_with_zr300_rw_indoor_falcon2.launch
``

2. Initialize MSF using ``rqt_copter``.

> **Checkpoint**: The ``world`` and ``state`` tfs from ``rviz`` should be aligned (x-axis pointing forward, y-axis pointing left). This could not be the case due to several reasons, such as inaccurate calibration. If only the yaw (heading) angle is offset, try to change it using the python script ``~/indigo_catkin_ws/src/rovio/src/init_rovio_enu.py``.

3. Run the ``keyboard`` interface node on your ground station computer:

``
$ROS_NAMESPACE=yourMavName rosrun keyboard keyboard
``

4. Turn on the motor in 'A' mode.

5. Switch to 'F' mode.

6. Activate the keyboard input window and type 'b'.

7. Send a goal pose message using ``rqt`` (``rqt`` can be opened by just typing ``rqt`` in a terminal). The figure below shows how to add a message publisher and the command mode. For the first test, please set x=0, y=0, z=1 for position and x=0, y=0, z=0, w=1 for orientation.

<p align="center"><img src="http://i.imgur.com/4xN0FgG.png" width="1000" /></p>

(Note: To see the image above in higher resolution, right click and select 'View Image'.)

You can change the goal pose, but **make sure that the surroundings are free and safe**. Your MAV should now be flying at 1m height.

These videos provide demonstrations:

#### Hovering
<p align="center"><a href="https://www.youtube.com/watch?v=J1dylSGhj4M&feature=youtu.be
" target="_blank"><img src="http://i.imgur.com/IiE1jIv.png" 
alt="Demonstration video" width="600" border="10"/></a></p>

#### Step response
<p align="center"><a href="https://www.youtube.com/watch?v=00MRpd3VIMc&feature=youtu.be
" target="_blank"><img src="http://i.imgur.com/gMF2ruQ.jpg" 
alt="Demonstration video" width="600" border="10"/></a></p>

### Congratulations! You have just finished building your own visual-inertial odometry-aided MAV! ☺
#### Please keep in mind that the platform is dangerous and requires a certain level of safety regulation. Enjoy the flights and be safe!