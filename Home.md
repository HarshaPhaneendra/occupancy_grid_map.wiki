# Welcome to the Occupancy Grid Map wiki

The "occupancy_grid_map" project with its branch "master", is a ROS node to generate occupancy grid map from scratch without using existing ROS packages.

--- < Model diagram > --- 

As shown in the diagram above, camera and laser sensors published data is been fed input to **"sensor measurement model"** to generate measurement values. Later these values are given to **"occupancy grid algorithm"** using 'inverse measurement model' to generate map.

--- < Output of OGM using pre-stored measurement values > ---

Unfortunately, I couldn't convert complex mathematical equations of 'sensor measurement model' into c++ code!! But at the meanwhile, I have used some **pre-stored measurement values** along with **corresponding robot's pose** to implement **'occupancy grid algorithm'**. Later this generate map is been visualised. The diagram below shows the same.

Since the whole chain link wasn't able to achieve above, I have incorporated **Real-Time Appearance-Based Mapping ([rtab_map](http://wiki.ros.org/rtabmap_ros)) ros-package** to generate **2d & 3d occupancy grid map** of gazebo office environment model. Here is the snapshot of generated occupancy map using 'rtab_map' ros-package.

![2d and 3d occupancy map generated using 'rtab_map' ros-package ](https://github.com/HarshaPhaneendra/occupancy_grid_map/blob/master/src/ogm_genrated_image/OGM%20from%202021-12-06%2020-59-39.png)


## System dependencies 
* Operating System : Linux 16.04 LTS (dual boot) - supports only until ros - kinetic distro
* ROS1 Distro : Kinetic 
* Gazebo : version 7.0 
* Cmake : version 3.5.1 (usually installed with ros distribution) 
* Programming language : C++ 

## Packages 
### 'my_robot' ROS-Node
* "urdf" - It consists of robot's 'universal robot descriptive format (URDF)' file, describing robot's joints, dimensions, color. Along with adding RGB-D camera and Lidar sensors to robot.
* "Launch" - It consists of 
1. 'mapping.launch' - To launch ROS-package "rtab_map" with manipulating its parameters to get fine tunes generated map. 
2. 'robot_description.launch' - To add robot's 'urdf' file.
3. 'teleop.launch' - To launch 'teleop_twist_keyboard' ros-package.
4. 'world.launch' - To launch a gazebo world of "small_office_layout" model and add a robot at the center of the world.
* "worlds" - It consists of small office environment model, with plenty of static objects (standing persons, tables, desk).

### 'ogm' ROS-Node
* "Data" - It consists of pre-recorded 'measurement values' and corresponding 'robot's pose' files of some random environment. 
* "include/ogm/ogm.h" - It consists of all relevant header files, along with certain occupancy map characteristics.
* "src/ogm.cpp" - Generation of 'occupancy grid map' using pre-stored measurement values and corresponding robot's pose values.

### scripts 
* "launch.sh" - Generation of OGM using 'rtab_map' ros-package. It consists of the following nodes/launch files 
1. 'world.launch'
2. 'teleop.launch'
3. 'mapping.launch'

* "ogm.sh" - Generation of OGM with pre-stored measurement values. It consists of the following nodes/launch files 
1. 'world.launch'
2. 'teleop.launch'
3. 'ogm' ros-node