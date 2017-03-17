This section provides you possible solutions that we have faced while developing DJI M100. Most are software issues (e.g., segmentation fault, or buffer overflow, ..) and we hope this helps you.

1. If you face a Buffer overflow from dji_sdk_node as shown below, the possible workaround would be commented out the following two lines from Onboard-SDK-ROS/dji_sdk/src/modules/dji_sdk_node_mission.cpp (line 354-355)

```
// rosAdapter->setMissionStatusCallback(&DJISDKMission::mission_status_callback, this);

// rosAdapter->setMissionEventCallback(&DJISDKMission::mission_event_callback, this);
```

Mission status and event callback functions are not being used for controlling M100. We are thus not registering two ros callback functions. Please note that this workaround may affect to other modules and temporal solution.

```
*** buffer overflow detected ***: /home/flourish/catkin_ws/devel/lib/dji_sdk/dji_sdk_node terminated
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x7338f)[0x7f9327fa438f]
/lib/x86_64-linux-gnu/libc.so.6(__fortify_fail+0x5c)[0x7f932803bc9c]
/lib/x86_64-linux-gnu/libc.so.6(+0x109b60)[0x7f932803ab60]
/home/flourish/catkin_ws/devel/lib/dji_sdk/dji_sdk_node(_ZN13DJISDKMission23mission_status_callbackEPhh+0x18)[0x500b58]
/home/flourish/catkin_ws/devel/lib/dji_sdk/dji_sdk_node(_ZN3DJI10onboardSDK7CoreAPI11recvReqDataEPNS0_6HeaderE+0xb0)[0x516220]
/home/flourish/catkin_ws/devel/lib/dji_sdk/dji_sdk_node(_ZN3DJI10onboardSDK7CoreAPI7callAppEPNS0_9SDKFilterE+0x54)[0x518534]
/home/flourish/catkin_ws/devel/lib/dji_sdk/dji_sdk_node(_ZN3DJI10onboardSDK7CoreAPI11byteHandlerEh+0x3a1)[0x519171]
/home/flourish/catkin_ws/devel/lib/dji_sdk/dji_sdk_node(_ZN3DJI10onboardSDK7CoreAPI8readPollEv+0x57)[0x514bd7]
/home/flourish/catkin_ws/devel/lib/dji_sdk/dji_sdk_node(_ZN3DJI10onboardSDK10ROSAdapter13APIRecvThreadEPv+0x10)[0x4b99b0]
/lib/x86_64-linux-gnu/libpthread.so.0(+0x8182)[0x7f9328b1e182]
/lib/x86_64-linux-gnu/libc.so.6(clone+0x6d)[0x7f932802b47d]
======= Memory map: ========
00400000-00569000 r-xp 00000000 08:05 21368163                           /home/flourish/catkin_ws/devel/.private/dji_sdk/lib/dji_sdk/dji_sdk_node
00768000-00769000 r--p 00168000 08:05 21368163                           /home/flourish/catkin_ws/devel/.private/dji_sdk/lib/dji_sdk/dji_sdk_node
00769000-0076b000 rw-p 00169000 08:05 21368163                           /home/flourish/catkin_ws/devel/.private/dji_sdk/lib/dji_sdk/dji_sdk_node
0076b000-0076c000 rw-p 00000000 00:00 0 
007d1000-00835000 rw-p 00000000 00:00 0                                  [heap]
```