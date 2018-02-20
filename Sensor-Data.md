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

See [here](http://erlerobotics.com/blog/erle-rover/) for further docu