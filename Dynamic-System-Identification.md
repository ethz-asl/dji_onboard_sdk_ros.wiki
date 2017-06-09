This page describes how to identify the underlying the dynamics of the MAV (i.e., roll, pitch, yaw rate, vertical velocity) by using _only on-board sensor measurements_ (no motion capture device). To complete this section, you need:

* Logitec F710 Gamepad ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 20)

The table below summarizes the inputs and outputs that we need to measure and the transfer functions that we want to identify:

<p align="center"><img src="http://i.imgur.com/n4TKJTt.png" width="900" /></p>

**Note**: We only need the z-axis component from the topics marked by the star. ``yourMavName`` will be prefixed as the ROS namespace of all topics.


***

1. **Set-up the N1 autopilot for publishing on-board velocity estimation.**

By default, the DJI on-board SDK node publishes IMU messages, whereas vertical velocity requires a setting to be made through the DJI adjustment application, as shown in the figure below. We only enable "Velocity(Ground frame)" at 50Hz. Under-the-hood, IMU and barometer readings are fused by a filter to obtain higher-frequency and more accurate estimates. Unfortunately, this source code in not publicly available.

<p align="center"><img src="http://i.imgur.com/mGDl8Sv.png" width="900" /></p>

2. **Prepare a joypad and plug its USB dongle into the NUC.**

Once you run the command below, you will be able to see the published joy topic, as shown below.

```
$roslaunch dji_sdk Onboard_joy_for_systemID.launch
```

Then, you will be able to see the ROS nodes below. Note that ``falcon2`` here corresponds to "yourMavName", as an example.

<p align="center"><img src="http://i.imgur.com/THcVbo7.png" width="700" /></p>

It's recommended to check the topics that are subscribed and published to using ``node_manager``. The figure below shows ``joy`` message (left) published by the ``joy_for_sys_id`` node and ``command/roll_pitch_yawrate_thrust`` (right) published by the ``rotors_joy_interface_for_m100`` node.

<p align="center"><img src="http://i.imgur.com/X0MULvu.png" width="1000" /></p>

In order to send command messages to the N1 autopilot, we require access permissions. This can be done by running a ``keyboard`` node in the ``yourMavName`` namespace on the ground station:

``
$ROS_NAMESPACE=falcon2 rosrun keyboard keyboard
``

This will cause a tiny window to pop up where keyboard events can be received. It's important to activate this window before sending keyboard commands; otherwise, no keydown messages will be sent.

<p align="center"><img src="http://i.imgur.com/a9SoFDq.png" width="100" /></p>

Now, you can turn on the motors and check whether your commanded messages are sent to the autopilot:

1. Turn on the motors by performing the action shown in the following figure (courtesy of DJI) on the light bridge 2 (your transmitter):

<p align="center"><img src="http://i.imgur.com/fZeaWEq.png" width="500" /></p>

2. Change/make sure the transmitter is set to "F" mode.
3. Click the keyboard window and type "b" to obtain control.
4. Check the virtual command topic ``dji_sdk/vc_cmd`` to see whether roll, pitch, yaw rate, and thrust commands are publishing as shown below. For safety reasons, it is recommended to remove all propellers during this test.

<p align="center"><img src="http://i.imgur.com/UOjohyy.png" width="500" /></p>

While sending the command through the joypad, you should also hear some vibrating sounds from the motors. If it seems that your commands are not executed, please check your "app_id" and "enc_key" from the ``Onboard_joy_for_systemID.launch`` file.

<p align="center"><img src="http://i.imgur.com/NIsd9Ty.png" width="800" /></p>