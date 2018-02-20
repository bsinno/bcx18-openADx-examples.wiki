There are several challenges you may want to try writing your own ROS nodes. For some problems pre-existing solutions are linked to which you may want to start with for getting to know the setup and its various components (the rover, ROS, Gazebo, ...). You are welcome to extend them as you see fit. For other problems you have to start from scratch.

## [Rover tutorials](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_1)

* Solve the maze tutorial. 
* Write your own line follower.
* Simultaneous localization and mapping (SLAM)

## Cloverleaf Interchange

There are many interesting [Gazebo models](https://bitbucket.org/osrf/gazebo_models/). Clone the whole repository with `hg clone https://bitbucket.org/osrf/gazebo_models/` into the `~/.gazebo/models` directory. You may first need to install [Mercurial](https://www.mercurial-scm.org/). You will find a model `cloverleaf_interchange` which you can add to a Gazebo simulation using the "Insert" tab within Gazebo. The following challenges may be interesting starting points:

* Change from one lane to the other one.
* Put an obstacle in front of the rover, overtake it, and go back to the original lane.
* Change direction from one road to the other going right, i.e. doing a 90° turn.
* Change direction from one road to the other going left, i.e. doing a 270° turn.

## Object follower

The [line follower example](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_3) may also be used to follow red objects. The `cricket ball` from the [Gazebo models](https://bitbucket.org/osrf/gazebo_models/) can e.g. be used as a target the rover steers towards.

* Write a ROS node which smoothly moves the `cricket ball` on a random path and have the rover follow it.
* Use a different model which the rover shall follow.