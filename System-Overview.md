This page contains a brief description of our DJI Matrice 100 (M100) system set-up using the [MPC controller](https://github.com/ethz-asl/mav_control_rw/tree/devel/dji_m100_linear) and [MSF framework](https://github.com/ethz-asl/ethzasl_msf) packages from ETHZ-ASL with our modified DJI SDK. For simplicity, we use the Vicon motion capture system for state estimation with MSF. This framework allows us to send position or ~~trajectory~~ commands directly to the DJI M100.

The following diagram illustrates our set-up. More details can be found in [our work](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Introduction#publications).

&nbsp;

<p align="center"><img src="https://drive.google.com/uc?export=view&id=0B-0CTsFowMRVUHVWWkRHak9HT1E" 
alt="System diagram" width="600" border="10"/></p>

This video provides a demonstration:

&nbsp;

<p align="center"><a href="http://www.youtube.com/watch?feature=player_embedded&v=06Nic6D-A1w
" target="_blank"><img src="https://drive.google.com/uc?export=view&id=0B-0CTsFowMRVMnc5Q3JMRFVmVGs" 
alt="Demonstration video" width="600" border="10"/></a></p>