## Simple ROS Node Example 

### Hello World Package in CPP

Open a terminal (ctrl+alt+t). Copy and paste the following codes into your terminal. 

**create catkin workspace**
```
cd ~
mkdir -p ros_ws/src
```

**initialize catkin workspace**
```cd ~/ros_ws
catkin init --workspace .
```

**create ros package (hello_world)**
```cd src
catkin create pkg -c roscpp rospy hello_world
＃ change working directory to source folder under package folder
cd hello_world/src
```

Open your favorite editor (e.g., Emacs, Sublime Text 3) to edit the package.xml and CMakeLists.txt files if you did something wrong when you created the package, or you want to add more information.

**Create hello_world_node.cpp file with following contents.**
```
// Include the ROS C++ APIs
#include <ros/ros.h>

// Standard C++ entry point
int main(int argc, char** argv) {
  // Announce this program to the ROS master as a "node" called "hello_world_node"
  ros::init(argc, argv, "hello_world_node");
  // Start the node resource managers (communication, time, etc)
  ros::start();
  // Broadcast a simple log message
  ROS_INFO_STREAM("Hello, world!");
  // Process ROS callbacks until receiving a SIGINT (ctrl-c)
  ros::spin();
  // Stop the node's resources
  ros::shutdown();
  // Exit tranquilly
  return 0;
}
```
Modify corresponding parts in the package.xml and CMakeLists.txt so that the catkin tools can help you to compile the executables correctly.

You can specify additional locations of header files, declare C++ executables and anything else you want to control in the Build part of the CMakeLists.txt file. For example, in this example, we only need to declare one C++ executable named hello_world_node and link the catkin library to the executable.

```
###########
## Build ##
###########

## Specify additional locations of header files
## Your package locations should be listed before other locations
# include_directories(include)

include_directories(
  ${catkin_INCLUDE_DIRS}
)

## Declare a C++ library
# add_library(hello_world
#   src/${PROJECT_NAME}/hello_world.cpp
# )

## Add cmake target dependencies of the library
## as an example, code may need to be generated before libraries
## either from message generation or dynamic reconfigure
# add_dependencies(hello_world ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})

## Declare a C++ executable
add_executable(hello_world_node src/hello_world_node.cpp)

## Add cmake target dependencies of the executable
## same as for the library above
# add_dependencies(hello_world_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})

## Specify libraries to link a library or executable target against
target_link_libraries(hello_world_node
  ${catkin_LIBRARIES}
)
```

It is not necessary to modify anything in the package.xml in this example. However, if you have multiple packages and some of the packages have sort of dependents on the other packages, you can modify the package.xml file to tell the catkin tools the dependent relationship of all the packages.

You should have a similar architecture tree as follows.
```
my_catkin_ws/
└── src
    └── hello_world
        ├── CMakeLists.txt [modified]
        ├── include
        │   └── hello_world
        ├── package.xml [modified]
        └── src
            └── hello_world_node.cpp [created]
```
You should have a similar architecture in your file browser as follows.
![image0](https://user-images.githubusercontent.com/5742488/189503368-2e265dff-8561-4da9-86da-615592092d02.png)

Now you are ready to compile the ROS package by catkin tools using the following command.

```
# add ROS environment variables to your current bash session (modify kinetic to lunar if you are using lunar)

source /opt/ros/kinetic/setup.bash

# since the above command will be used quite frequently, we can add an alias into ~/.bashrc as follows

# echo "'source /opt/ros/kinetic/setup.bash'" >> ~/.bashrc

#### Build the package
catkin build hello_world
```

After compiling the package, you can launch the ROS node. Please do remember to start a the roscore before executing the node.

```
# add catkin workspace environment variables to your current bash session
source ~/catkin_ws/devel/setup.bash

# run the node (executable)
rosrun hello_world hello_world_node
```

By running the node, you should be able to observe the following results in your terminal.

[ INFO] [1475573239.386991148]: Hello, world!

![image1](https://user-images.githubusercontent.com/5742488/189503356-c7c15245-7031-41ac-9805-77be2d6cfd8a.png)

