This page describes how to create the serial wiring. To complete this section, you need:

* FTDI converter ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 11)
* UART cable for M100 ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 12)
* Short USB Mini B cable ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 18)

## Step
1. Connect the FTDI converter ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 11) to the UART cable ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 12). Note that the TXD of the UART cable (yellow) is connected to the RX of the FTDI module, and that the RXD (red) is connected to the TX as shown below. Please double check the connection to ensure you receive messages from the N1 autopilot.

<p align="center"><img src="http://i.imgur.com/SxTHOLM.png" width="600" /></p>

Then, conntect the FTDI module to the USB Mini B cable ([Parts List](https://github.com/ethz-asl/dji_onboard_sdk_ros/wiki/Parts-List), ID 18) as shown below.

<p align="center"><img src="http://i.imgur.com/4vRKpQA.png" width="600" /></p>

2. Once the cables are assembled, connect the UART cable to the port named "UART_CAN2" that is on the right side of the drone (see figure below, left). Finally, connect the USB to the front of the USB port of the NUC as shown below (right).

<p align="center"><img src="http://i.imgur.com/YbrEb4G.png" width="600" /></p>