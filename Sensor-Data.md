This provides an overview of the different data sources available at the hackathon.

## 1. Appstacle Rover

See the [APP4MC-Rover](https://app4mc-rover.github.io/rover-docs/index.html) for further documentation. Especially [Rover Telemetry UI](https://app4mc-rover.github.io/rover-docs/content/rovertelemetry.html) contains all the sensor data details and [Rover Hardware](https://app4mc-rover.github.io/rover-docs/content/roverhw.html) the sensor hardware details.

Data from the "telemetry" topic will be available live as ROS1 messages (see [Live Messages](Live-Messages)) and offline in the data lake stored as JSON (see [Azure Storage](Azure-Storage)).

### Sensors

* IMU
* Magnetometer
* Infrared
* Ultrasonic

### ROS Topics

For more information about e.g. the sensor message types see http://wiki.ros.org/sensor_msgs.

| Topic                                | Type               |
|------------------------------------- | ------------------ |
| /appstacle/rover/raw                 | std_msgs/String    |
| /appstacle/rover/imu                 | sensor_msgs/Imu    |
| /appstacle/rover/bearing             | std_msgs/Float32   |
| /appstacle/rover/infrared/frontleft  | sensor_msgs/Range  |
| /appstacle/rover/infrared/frontright | sensor_msgs/Range  |
| /appstacle/rover/infrared/rearleft   | sensor_msgs/Range  |
| /appstacle/rover/infrared/rearright  | sensor_msgs/Range  |
| /appstacle/rover/ultrasonic/front    | sensor_msgs/Range  |
| /appstacle/rover/ultrasonic/rear     | sensor_msgs/Range  |
| /appstacle/rover/utilization/core0   | std_msgs/Float32   |
| /appstacle/rover/utilization/core1   | std_msgs/Float32   |
| /appstacle/rover/utilization/core2   | std_msgs/Float32   |
| /appstacle/rover/utilization/core3   | std_msgs/Float32   |
| /tf                                  | tf2_msgs/TFMessage |

## 2. ROS AD Rover / Gazebo Simulator

See [here](http://erlerobotics.com/blog/erle-rover/) for further documentation.

Data will be available live as ROS1 messages (see [Live Messages](Live-Messages)).

### Sensors

* GPS
* IMU
* Camera
* LaserScan
* Sonar

### ROS Topics

For more information about e.g. the sensor message types see http://wiki.ros.org/sensor_msgs.

| Topic                                                               | Type                                   |
|-------------------------------------------------------------------- | ---------------------------------------|
| /clock                                                              | rosgraph_msgs/Clock                    |
| /diagnostics                                                        | diagnostic_msgs/DiagnosticArray        |
| /gazebo/link_states                                                 | gazebo_msgs/LinkStates                 |
| /gazebo/model_states                                                | gazebo_msgs/ModelStates                |
| /gazebo/parameter_descriptions                                      | dynamic_reconfigure/ConfigDescription  |
| /gazebo/parameter_updates                                           | dynamic_reconfigure/Config             |
| /gazebo/set_link_state                                              | gazebo_msgs/LinkState                  |
| /gazebo/set_model_state                                             | gazebo_msgs/ModelState                 |
| /mavlink/from                                                       | mavros_msgs/Mavlink                    |
| /mavlink/to                                                         | mavros_msgs/Mavlink                    |
| /mavros/battery                                                     | mavros_msgs/BatteryStatus              |
| /mavros/cam_imu_sync/cam_imu_stamp                                  | mavros_msgs/CamIMUStamp                |
| /mavros/extended_state                                              | mavros_msgs/ExtendedState              |
| /mavros/global_position/compass_hdg                                 | std_msgs/Float64                       |
| /mavros/global_position/global                                      | sensor_msgs/NavSatFix                  |
| /mavros/global_position/local                                       | nav_msgs/Odometry                      |
| /mavros/global_position/raw/fix                                     | sensor_msgs/NavSatFix                  |
| /mavros/global_position/raw/gps_vel                                 | geometry_msgs/TwistStamped             |
| /mavros/global_position/rel_alt                                     | std_msgs/Float64                       |
| /mavros/imu/atm_pressure                                            | sensor_msgs/FluidPressure              |
| /mavros/imu/data_raw                                                | sensor_msgs/Imu                        |
| /mavros/imu/data                                                    | sensor_msgs/Imu                        |
| /mavros/imu/mag                                                     | sensor_msgs/MagneticField              |
| /mavros/imu/temperature                                             | sensor_msgs/Temperature                |
| /mavros/local_position/odom                                         | nav_msgs/Odometry                      |
| /mavros/local_position/pose                                         | geometry_msgs/PoseStamped              |
| /mavros/local_position/velocity                                     | geometry_msgs/TwistStamped             |
| /mavros/manual_control/control                                      | mavros_msgs/ManualControl              |
| /mavros/mission/waypoints                                           | mavros_msgs/WaypointList               |
| /mavros/radio_status                                                | mavros_msgs/RadioStatus                |
| /mavros/rc/in                                                       | mavros_msgs/RCIn                       |
| /mavros/rc/out                                                      | mavros_msgs/RCOut                      |
| /mavros/rc/override                                                 | mavros_msgs/OverrideRCIn               |
| /mavros/setpoint_accel/accel                                        | geometry_msgs/Vector3Stamped           |
| /mavros/setpoint_position/local                                     | geometry_msgs/PoseStamped              |
| /mavros/setpoint_raw/attitude                                       | mavros_msgs/AttitudeTarget             |
| /mavros/setpoint_raw/global                                         | mavros_msgs/GlobalPositionTarget       |
| /mavros/setpoint_raw/local                                          | mavros_msgs/PositionTarget             |
| /mavros/setpoint_raw/target_attitude                                | mavros_msgs/AttitudeTarget             |
| /mavros/setpoint_raw/target_global                                  | mavros_msgs/GlobalPositionTarget       |
| /mavros/setpoint_raw/target_local                                   | mavros_msgs/PositionTarget             |
| /mavros/setpoint_velocity/cmd_vel                                   | geometry_msgs/TwistStamped             |
| /mavros/state                                                       | mavros_msgs/State                      |
| /mavros/time_reference                                              | sensor_msgs/TimeReference              |
| /mavros/vfr_hud                                                     | mavros_msgs/VFR_HUD                    |
| /mavros/wind_estimation                                             | geometry_msgs/TwistStamped             |
| /rosout_agg                                                         | rosgraph_msgs/Log                      |
| /rosout                                                             | rosgraph_msgs/Log                      |
| /rover/command/motor_speed                                          | mav_msgs/CommandMotorSpeed             |
| /rover/fix/position/parameter_descriptions                          | dynamic_reconfigure/ConfigDescription  |
| /rover/fix/position/parameter_updates                               | dynamic_reconfigure/Config             |
| /rover/fix                                                          | sensor_msgs/NavSatFix                  |
| /rover/fix/status/parameter_descriptions                            | dynamic_reconfigure/ConfigDescription  |
| /rover/fix/status/parameter_updates                                 | dynamic_reconfigure/Config             |
| /rover/fix_velocity                                                 | geometry_msgs/Vector3Stamped           |
| /rover/fix/velocity/parameter_descriptions                          | dynamic_reconfigure/ConfigDescription  |
| /rover/fix/velocity/parameter_updates                               | dynamic_reconfigure/Config             |
| /rover/front/camera_front_info                                      | sensor_msgs/CameraInfo                 |
| /rover/front/image_front_raw/compressedDepth/parameter_descriptions | dynamic_reconfigure/ConfigDescription  |
| /rover/front/image_front_raw/compressedDepth/parameter_updates      | dynamic_reconfigure/Config             |
| /rover/front/image_front_raw/compressedDepth                        | sensor_msgs/CompressedImage            |
| /rover/front/image_front_raw/compressed/parameter_descriptions      | dynamic_reconfigure/ConfigDescription  |
| /rover/front/image_front_raw/compressed/parameter_updates           | dynamic_reconfigure/Config             |
| /rover/front/image_front_raw/compressed                             | sensor_msgs/CompressedImage            |
| /rover/front/image_front_raw                                        | sensor_msgs/Image                      |
| /rover/front/image_front_raw/theora/parameter_descriptions          | dynamic_reconfigure/ConfigDescription  |
| /rover/front/image_front_raw/theora/parameter_updates               | dynamic_reconfigure/Config             |
| /rover/front/image_front_raw/theora                                 | theora_image_transport/Packet          |
| /rover/front/parameter_descriptions                                 | dynamic_reconfigure/ConfigDescription  |
| /rover/front/parameter_updates                                      | dynamic_reconfigure/Config             |
| /rover/gazebo/command/motor_speed                                   | mav_msgs/CommandMotorSpeed             |
| /rover/ground_truth/imu                                             | sensor_msgs/Imu                        |
| /rover/ground_truth/odometry                                        | nav_msgs/Odometry                      |
| /rover/ground_truth/pose                                            | geometry_msgs/PoseStamped              |
| /rover/ground_truth/pose_with_covariance                            | geometry_msgs/PoseWithCovarianceStamped|
| /rover/ground_truth/position                                        | geometry_msgs/PointStamped             |
| /rover/ground_truth/transform                                       | geometry_msgs/TransformStamped         |
| /rover/imu                                                          | sensor_msgs/Imu                        |
| /scan                                                               | sensor_msgs/LaserScan                  |
| /sonar_down                                                         | sensor_msgs/Range                      |
| /sonar_front                                                        | sensor_msgs/Range                      |
| /tf_static                                                          | tf2_msgs/TFMessage                     |
| /tf                                                                 | tf2_msgs/TFMessage                     |

## 3. Formula Student Kettcar

Data will be available offline as ROS1 [bag](http://wiki.ros.org/Bags) files in the data lake (see [Azure Storage](Azure-Storage)).

### Sensors

* LiDAR
* Stereo Camera

### ROS Topics

For more information about e.g. the sensor message types see http://wiki.ros.org/sensor_msgs.

| Topic                                                      | Type                                  |
| ---------------------------------------------------------- | ------------------------------------- |
| /diagnostics                                               | diagnostic_msgs/DiagnosticArray       |
| /rosout                                                    | rosgraph_msgs/Log                     |
| /rosout_agg                                                | rosgraph_msgs/Log                     |
| /scan                                                      | sensor_msgs/LaserScan                 |
| /tf                                                        | tf2_msgs/TFMessage                    |
| /tf_static                                                 | tf2_msgs/TFMessage                    |
| /velodyne_nodelet_manager/bond                             | bond/Status                           |
| /velodyne_nodelet_manager_cloud/parameter_descriptions     | dynamic_reconfigure/ConfigDescription |
| /velodyne_nodelet_manager_cloud/parameter_updates          | dynamic_reconfigure/Config            |
| /velodyne_nodelet_manager_driver/parameter_descriptions    | dynamic_reconfigure/ConfigDescription |
| /velodyne_nodelet_manager_driver/parameter_updates         | dynamic_reconfigure/Config            |
| /velodyne_nodelet_manager_laserscan/parameter_descriptions | dynamic_reconfigure/ConfigDescription |
| /velodyne_nodelet_manager_laserscan/parameter_updates      | dynamic_reconfigure/Config            |
| /velodyne_packets                                          | velodyne_msgs/VelodyneScan            |
| /velodyne_points                                           | sensor_msgs/PointCloud2               |
| /zed/depth/camera_info                                     | sensor_msgs/CameraInfo                |
| /zed/depth/depth_registered                                | sensor_msgs/Image                     |
| /zed/left/camera_info                                      | sensor_msgs/CameraInfo                |
| /zed/left/image_raw_color                                  | sensor_msgs/Image                     |
| /zed/left/image_rect_color                                 | sensor_msgs/Image                     |
| /zed/odom                                                  | nav_msgs/Odometry                     |
| /zed/point_cloud/cloud_registered                          | sensor_msgs/PointCloud2               |
| /zed/rgb/camera_info                                       | sensor_msgs/CameraInfo                |
| /zed/rgb/image_raw_color                                   | sensor_msgs/Image                     |
| /zed/rgb/image_rect_color                                  | sensor_msgs/Image                     |
| /zed/right/camera_info                                     | sensor_msgs/CameraInfo                |
| /zed/right/image_raw_color                                 | sensor_msgs/Image                     |
| /zed/right/image_rect_color                                | sensor_msgs/Image                     |
| /zed/zed_wrapper_node/parameter_descriptions               | dynamic_reconfigure/ConfigDescription |
| /zed/zed_wrapper_node/parameter_updates                    | dynamic_reconfigure/Config            |