## 1. Appstacle Rover

### Remote Access

Data transfer via ROS messages.

You can connect with your ROS tools to the remote ROS1 master on a specific port. This can be achieved by setting the environment variable `ROS_MASTER_URI=http://hono-listener.eastus.cloudapp.azure.com:<PORT>`.

* 10001 for rover1
* 10002 for rover2
* 10003 for rover3

This setup may not work properly based on the network settings at the venue (NAT).

### Local Access

Data transfer via AMQP 1.0 messages.

The AMQP endpoint is `bcx18-service-bus.servicebus.windows.net:5671`.

#### Data Mapping

##### Topics

There will be one topic per rover.

* rover1
* rover2
* rover3

##### Subscriptions

There will be one subscription per team.

A subscription can be accessed as follows `<TOPIC>/Subscriptions/<SUBSCRIPTION>`.

#### Tools

The following scripts are provided inside the VM in the folder `~/eclipse-hono/apps/`.

* `persist-appstacle-rover-data-to-disk`
* `publish-appstacle-rover-data-to-ros1`

You can use these scripts to receive the live data locally.

For a quick insight you can also use [cli-proton-python](https://testpypi.python.org/pypi/cli-proton-python) to subscribe to the data:
```bash
cli-proton-python-receiver --broker-url 'amqps://<USERNAME>:<PASSWORD>@bcx18-service-bus.servicebus.windows.net/<TOPIC>/Subscriptions/<SUBSCRIPTION>' --conn-allowed-mechs=PLAIN --log-msgs body
```

#### Credentials

The credentials for access to the endpoint will be provided at the venue.

We will provide
* a team-specific `subscription` name 
* `username/password` credentials

## 2. ROS AD Rover / Gazebo Simulator

You can connect with your ROS tools to the local ROS1 master over which a connection to Gazebo can be established. In general, ROS and Gazebo could be used independently, but the [ROS integration of Gazebo](http://gazebosim.org/tutorials?tut=ros_overview) is used throughout.

Gazebo consists of the server `gzserver` which runs the simulation and the client `gzclient` which runs the GUI. This both visualizes the simulation and can moreover be used to interact with it, e.g. to add and remove models. Server and client may run on different machines, such that you may run the simulation remotely and visualize locally. You must set `GAZEBO_IP` and `GAZEBO_MASTER_URI` accordingly in such a setup. See http://gazebosim.org/tutorials?tut=components for further details.

The provided virtual machine is configured with the static IP `192.168.50.4` and by default the Gazebo master runs on port `11345`, therefore `GAZEBO_MASTER_URI=192.168.50.4:11345` by default. See `host-scripts/connect-gazebo-client.sh` for an example how to connect. Note that versions of Gazebo server and client must be identical. We use Gazebo 7.9.

## 3. Formula Student Kettcar

There is no live data available.