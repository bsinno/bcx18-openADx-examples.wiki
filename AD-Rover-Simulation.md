# General information
## Links
* [Configuration](http://docs.erlerobotics.com/simulation/configuring_your_environment) (already performed during [VM Provisioning](https://github.com/bsinno/bcx18-openADx-examples/wiki/Preparation:-Setup-of-virtual-machine))
* Tutorials: 
  * completely integrated: [1](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_1), [2](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_2), [3](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_3)
  * partially integrated: [4](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_4), [5](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_5)
## Start a simulation
There are several ways to start a rover simulation:
* Start scripts in home directory `~/start-rover-*.sh`
  * allow an easy start "out-of-the-box"
  * demonstrate the use of Tmuxinator
  * headless scripts do not start the Gazebo GUI `gzclient`, but only the Gazebo server `gzserver` (cf. [Gazebo components](http://gazebosim.org/tutorials?tut=components))
* [Tmuxinator](https://github.com/tmuxinator/tmuxinator)
  * utilizes Tmux as a terminal multiplexer to comfortably work with several terminals
  * The directory `~/.tmuxinator/` contains several yaml files in each of which a distinct Tmux terminal configuration is described.
  * To start e.g. `~/.tmuxinator/sample.yml` run `tmuxinator sample` or `mux sample`. Tmux is opened along with several panes in which the different simulation processes are started.
* Manual start
  * The tutorial websites provide explanations for which processes have to be started in which order. The Tmuxinator files automate this process.
  * The scripts `source_*.sh` and `gazebo_environment.sh` may be helpful. Note that it is important to first source ROS and only afterwards the simulation environment.
* Occasionally, starting a simulation does not work smoothly. For troubleshooting the following hints may be helpful:
  * restart the script
  * close the ardupilot xterm window
  * remove the directory `/tmp/APMrover2.build` which is built the first time a simulation is started. Additionally, it may be necessary to run `sudo make install` in `~/rover-simulation/aruco-2.0.19/build`.
## Simulations
* empty simulation, maze, line-follower
* all required components for the given simulations are managed in a [catkin workspace](http://wiki.ros.org/catkin/Tutorials) `~/rover-simulation/ros_catkin_ws/`
* ROS launch files are stored within the catkin workspace at `src/ardupilot_sitl_gazebo_plugin/ardupilot_sitl_gazebo_plugin/launch/`
  * In case you encounter the following error `ResourceNotFound: drcsim_model_resources` when starting a different launch file, you have to use the patch script `~/patch_launch_file.sh` in order to remove references to the package `drcsim_model_resources`. All supported launch files have been patched accordingly, however.
## Steering
* manual mode
  * with the exception of the line follower this is the default configuraiton for all simulations
  * the parameter `SYSID_MYGCS` has to be set to 255 via
    * `rosrun mavros mavparam set SYSID_MYGCS 255`
    * `param set SYSID_MYGCS 255` in the MAV-proxy console
  * In the MAV-proxy console you may use `rc 1 yaw` or `rc 3 throttle` with values between 1100 and 1900 for `yaw` and `throttle`
* steering via ROS commands
  * the parameter `SYSID_MYGCS` has to be set to 1 via
    * `rosrun mavros mavparam set SYSID_MYGCS 1`
    * `param set SYSID_MYGCS 1` in the MAV-proxy console
  * `rostopic pub /mavros/rc/override mavros_msgs/OverrideRCIn '[yaw, 0, throttle, 0, 0, 0, 0, 0]'` with `yaw` and `throttle` values between 1100 and 1900
* steering via a ROS node
  * An exemplatory ROS node is provided in `~/local-ros-nodes/rover_control/src/rover_control.py`.
  * This script may be run with parameters `yaw` and `throttle`: `python rover_control.py yaw throttle`
  * In the tutorials further ROS packages with ROS nodes are provided and used with `rosrun erle_rover_explorer erle_rover_explorer.py` for the maze simulation. They may be helpful for getting you started with writing your own node.
## Gazebo
* The Gazebo simulation consists of Gazebo server `gzserver` and Gazebo client `gzclient` which can in principle run on different systems.
* When starting a simulation within the VM in the headless variant, i.e. without `gzclient`, you may connect to it from the host system using the script `host-scripts/connect-gazebo-client.sh`. Several important environment variables are already set in that script.
* For this variant a working Gazebo installation, version 7.9., is required (neither 7.0, nor 7.10, nor 8, ...). If you would like to install it on your Ubuntu 16.04 machine you have to follow the steps outlined in `vm-scripts/30-provision-rover.sh`, section `Install Gazebo 7.9`. You have to explicitly download deb-files and install them via `dpkg -i`.
## RViz
RViz visualization is possible with some additional work:
### RViz 1
* It may be startet via `rosrun rviz rviz` or from the host via `host-scripts/connect-rviz.sh` (note the setting of network environment variables). 
* The image display may very simply be connected to the rover camera. The image topic is named `/rover/front/image_front_raw`.
* The camera display needs additional information beyond the name of the aforementioned image topic. The display setting 'Global Options | Fixed Frame' needs to be set to `rover_frontcam` and the camera info topic must be relayed to a topic with a slightly different name via `rosrun topic_tools relay /rover/front/camera_front_info /rover/front/camera_info`.
* For further visualizations, often further `tf`-information is needed which requires more work, see [ROS tutorials](http://wiki.ros.org/urdf/Tutorials) for more information. You need to run two more nodes, e.g. by adding the following two lines to the launch file:

1. `<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher" />`
2. `<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher" />`
### RViz 2
* For running the ROS 2 version of RViz, e.g. on a Windows host ([installation instructions](https://github.com/ros2/ros2/wiki/Windows-Install-Binary)), you need to translate the ROS 1 messages from the rover simulation to ROS 2 messages. This may be done with the [ROS bridge](https://github.com/ros2/ros1_bridge) which you can start with `ros2 run ros1_bridge dynamic_bridge --bridge-all-1to2-topics` after sourcing both ROS1 and ROS2 setup scripts.
* Again you need to relay camera info messages to a different topic. For this run `rosrun topic_tools relay /rover/front/camera_front_info /rover/front/image_front_raw/camera_info`.
* The file `~/.tmuxinator/rover-bridge-rviz2-camera-display.yml` should give you a head start.
## Network interference
* multiple separated ROS 1 setups may be run within the same network utilizing `ROS_MASTER_URI` and `ROS_IP`, cf. http://wiki.ros.org/ROS/NetworkSetup
* In general it is recommended to configure with IPs only (i.e. not use `ROS_HOSTNAME`) unless a bidirectional name resolution is setup. See link above.
* In ROS 2 there is no central master node anymore which helps to separate setups within the same network. Use `ROS_DOMAIN_ID` instead.