## [`roscore`](https://wiki.ros.org/roscore) and [`roslaunch`](https://wiki.ros.org/roslaunch)
* `roslaunch <launchfile>`: run a launch file (which starts a `roscore` if none is running)
* `roscore -p <port>`: start a roscore process directly on given port

## [`rosnode`](https://wiki.ros.org/rosnode)
* `rosnode list`: show all running nodes
* `rosnode info <nodename>`: show infos for node
* `rosnode ping <nodename>`: try to reach a running node

## [`rosbag`](https://wiki.ros.org/rosbag)
* `rosbag info <bagfile>`: show all topics contained in a bagfile
* `rosbag play <bagfile>`: play all messages recorded in a bagfile
* `rosbag record -o <bagfile> -a`: record all topics into a bagfile

## [`rostopic`](https://wiki.ros.org/rostopic)
* `rostopic echo <topic_name>`: listen to topic
* `rostopic list`: show all published and subscribed topics
* `rostopic pub <topic_name> <message_type> 'data'`: manually publish a message to a topic, e.g.
`rostopic pub /flip_image std_msgs/Bool '{data:true}'` or `rostopic pub /mavros/rc/override mavros_msgs/OverrideRCIn '[yaw, 0, throttle, 0, 0, 0, 0, 0]'`
* `rostopic info <topic_name>`: print infos about topic
* `rostopic type <topic_name>`: the type of the topic

## [`rviz`](https://wiki.ros.org/rviz)
Tool for visualizing sensor data

## [`rqt_console`](https://wiki.ros.org/rqt_console)
GUI for displaying and filtering ROS messages