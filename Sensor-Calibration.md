This page briefly introduces methods of intrinsic and extrinsic sensor calibration. More details can be found in the documentation of our multi-purpose calibration toolbox, [Kalibr](https://github.com/ethz-asl/kalibr).

We also provide an example calibration dataset that was obtained from our MAV. You can clone it using the command below:

```
git clone https://enddl22@bitbucket.org/enddl22/zr300_calibration.git
```

In the example dataset, the script ```all_calibration.sh``` performs all necessary calibration procedures such as fish-eye camera intrinsic calibration, fish-eye camera and ZR300 IMU extrinsic calibration, and fish-eye camera and DJI IMU extrinsic calibration. The figure below is a screenshot of tag detection and corners extraction.

<p align="center"><img src="http://i.imgur.com/ib8hQaW.png" width="800" /></p>

We expect two final outputs from this sensor calibration procedure: ROVIO and MSF calibration parameters as ``.yaml`` files. Please consult the example calibration dataset and [Kalibr](https://github.com/ethz-asl/kalibr) page for more in-depth explanations.

To perform your own sensor calibration, record three topics (fish-eye image, ZR300 IMU, and DJI M100 IMU data), change the .bag name in ```all_calibration.sh```, then run this script.

<p align="center"><img src="http://i.imgur.com/SIyQauo.png" width="400" /></p>

The final results are stored in the ``calibrationResults`` folder: ``msf_parameters_falcon2_realsense-2017-05-11-18-42-09.yaml``, ``rovio_cam2.yaml`` and ``rovio_test.info``. Open ROVIO-related files and change ``cam2