This page describes how to identify the underlying the dynamics of the MAV (i.e., roll, pitch, yaw rate, vertical velocity) by using _only on-board sensor measurements_ (no motion capture device). To complete this section, you need:

* Logitec F710 Gamepad ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 20)

The table below summarizes the inputs and outputs that we need to measure and the transfer functions that we want to identify:

<p align="center"><img src="http://i.imgur.com/n4TKJTt.png" width="900" /></p>

**Note**: We only need the z-axis component from the topics marked by the star. ``yourMavName`` will be prefixed as the ROS namespace of all topics.


***

**1. Set-up the N1 autopilot for publishing on-board velocity estimation.**

By default, the DJI on-board SDK node publishes IMU messages, whereas vertical velocity requires a setting to be made through the DJI adjustment application, as shown in the figure below. We only enable "Velocity(Ground frame)" at 50Hz. Under-the-hood, IMU and barometer readings are fused by a filter to obtain higher-frequency and more accurate estimates. Unfortunately, this source code in not publicly available.

<p align="center"><img src="http://i.imgur.com/mGDl8Sv.png" width="900" /></p>

**2. Prepare a joypad and plug its USB dongle into the NUC.**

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

**3. Perform manual flights using a joypad and record relevant data for system identification.**

To perform dynamic system identification, we need two sets of data: input and output. The input is our joypad command (``dji_sdk/vc_cmd``) and the outputs are the IMU (``dji_sdk/imu``) and velocity (``dji_sdk/velocity``). A motion capture device (VICON) is unnecessary. The figure below shows the experimental set-up used for this task. The joypad sends virtual RC commands to the NUC, which has a plugged-in bluetooth receiver.

<p align="center"><img src="http://i.imgur.com/T2xA3cg.png" width="400" /></p>

#### Roll and pitch attitude dynamics system identification

An example can be obtained by running the following command. Note that the package does not have to be in your workspace as it is independent from ROS.

``
$git clone https://github.com/ethz-asl/mav_system_identification -b DJI_M100_sysID
``

_1. First-order dynamics_

A MATLAB script that estimates the underlying roll and pitch dynamics of the MAV is located in ``~/indigo_catkin_ws/src/mav_system_identification/falcon2_sysID/falcon2_sysid_roll_pitch_onboard.m``. Open MATLAB and run the script. You will be shown 9 figures. As shown below, we collected two datasets (one for training a model and the other for testing it)

<p align="center"><img src="http://i.imgur.com/cTQdUGo.png" width="1000" /></p>

We can see the estimated pitch and roll moments shown below. We use a 1st order model that provides a ~70% fit.

<p align="center"><img src="http://i.imgur.com/414Ul1d.png" width="1000" /></p>

The MATLAB console output also clearly motivates the use of MPC, as indicated below in **bold**:

<pre>
The roll model is estimated using experiment 1 and validated on data from experiment 2
The roll model fits the validation data with 77.2798 %
The pitch model is estimated using experiment 1 and validated on data from experiment 2
The pitch model fits the validation data with 75.301 %
Roll estimated transfer function is: 
ans =
 
  From input "roll_{cmd}" to output "roll":
   4.349
  --------
  s + 3.95
Continuous-time transfer function.
roll tau=<b>0.253</b>, gain=<b>1.101</b>
Pitch estimated transfer function is: 
ans =
  From input "pitch_{cmd}" to output "pitch":
    4.102
  ---------
  s + 3.739
Continuous-time transfer function.
pitch tau=<b>0.267</b>, gain=<b>1.097</b>
</pre>

_2. Second-order dynamics_

The second-order dynamics model for the disturbance observed in MPC is estimated in a similar manner. First, change Line 216 in ``falcon2_sysid_roll_pitch_onboard.m`` from ``np=1`` to ``np=2``. This represents the number of poles in a system.

Run the script and you will be able to see the figures below, accompanied by the MATLAB console output.

<p align="center"><img src="http://i.imgur.com/dBGKsmz.png" width="1000" /></p>

<pre>
The roll model is estimated using experiment 1 and validated on data from experiment 2
The roll model fits the validation data with 86.2258 %
The pitch model is estimated using experiment 1 and validated on data from experiment 2
The pitch model fits the validation data with 87.0233 %
Roll estimated transfer function is: 
ans =
  From input "roll_{cmd}" to output "roll":
          38.27
  ---------------------
  s^2 + 7.287 s + 40.16
Continuous-time transfer function.
roll omega=<b>6.337</b>, gain=<b>0.953</b>, <b>damping=0.575</b>
Pitch estimated transfer function is: 
ans =
  From input "pitch_{cmd}" to output "pitch":
         39.24
  --------------------
  s^2 + 6.94 s + 41.45
Continuous-time transfer function.
pitch omega=<b>6.438</b>, gain=<b>0.947</b>, damping=<b>0.539</b>
</pre>

#### Yaw rate dynamics system identification

A MATLAB script that estimates the underlying yaw rate dynamics of the MAV is located in ``~/indigo_catkin_ws/src/mav_system_identification/falcon2_sysID/falcon2_sysID/falcon2_sysid_yaw_rate_onboard.m``. First- and second-order dynamics system identification will be performed, as in the previous sub-section.

_1. First-order dynamics_

Running the script will produce the figures shown below.

<p align="center"><img src="http://i.imgur.com/vAuc8AT.png" width="1000" /></p>

<pre>
The yawrate model is estimated using experiment 1 and validated on data from experiment 2
The yawrate model fits the validation data with 75.9647 %
yawrate estimated transfer function is: 
ans =
  From input "yawrate_{cmd}" to output "yawrate":
    2.689
  ---------
  s + 3.111
Continuous-time transfer function.
yawrate gain=<b>0.865</b>, tau=<b>0.321</b>
</pre>

_2. Second-order dynamics_

As in the previous sub-section, the second-order dynamics model of the MPC disturbance observer will be estimated. Change line 144 in ``falcon2_sysid_yaw_rate_onboard.m`` from ``np=1`` to ``np=2``. Run the script.

<p align="center"><img src="http://i.imgur.com/LUZGmsz.png" width="400" /></p>

<pre>
The yawrate model is estimated using experiment 1 and validated on data from experiment 2
The yawrate model fits the validation data with 77.9918 %
yawrate estimated transfer function is: 
ans =
  From input "yawrate_{cmd}" to output "yawrate":
          67.41
  ---------------------
  s^2 + 24.82 s + 79.55
 
Continuous-time transfer function.
yawrate omega=<b>8.919</b>, gain=<b>0.847</b>, damping=<b>1.391</b>
</pre>

#### Vertical velocity dynamics system identification

Only the first-order dynamics are needed for vertical velocity. The corresponding MATLAB script is located in ``~/indigo_catkin_ws/src/mav_system_identification/falcon2_sysID/falcon2_sysid_height_onboard.m``. Running the script will produce the figures below.

<p align="center"><img src="http://i.imgur.com/lLSCHdR.png" width="1000" /></p>

<pre>
The thrust model fits the validation data with 79.69 %
Thrust estimated transfer function is: 
ans =
 From input "thrust_{cmd}" to output "thrust":
    2.594
  ---------
  s + 2.199
 
Continuous-time transfer function.
 
thrust gain=<b>1.180</b>, tau=<b>0.455</b>
</pre>

#### Summary

<p align="center"><img src="http://i.imgur.com/Gaz8eBz.png" width="800" /></p>

These parameters need to be filled in in the MPC set-up files:

* ``~/indigo_catkin_ws/src/mav_control_rw/mav_linear_mpc_m100/resources/linear_mpc_yourMavName.yaml``
* ``~/indigo_catkin_ws/src/mav_control_rw/mav_disturbance_observer/resources/disturbance_observer_yourMavName.yaml``

As example, you can find two files for our test platform, falcon2, at:

* ``~/indigo_catkin_ws/src/mav_control_rw/mav_linear_mpc_m100/resources/linear_mpc_falcon2.yaml``
* ``~/indigo_catkin_ws/src/mav_control_rw/mav_disturbance_observer/resources/disturbance_observer_falcon2.yaml``

**4. Finally, measure the total mass of the MAV using a scale.**

<p align="center"><img src="http://i.imgur.com/mMkEnps.jpg" width="400" /></p>

In our case, this is 2895.3g.

### Congratulations! You have performed full dynamic system identification for your MAV.
⇒ You can now move on to performing a [step response](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/First-Autonomous-Flight%3A-Hover-and-Step-Response) in your first autonomous flight.