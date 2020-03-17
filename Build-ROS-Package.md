The package control-box-rst is a non-catkin Package, also called a third-party package in the ROS ecosystem.
However, a package manifest (`package.xml`) is provided to allow its straightforward utilization in a ROS workspace.

# Building

Unfortunately, you cannot use `catkin_make` to build your workspace if it consist of third-party packages like control-box-rst. However, there are several other options to build the package properly:

## Individual Build and Install

This one is the best option if you do not plan to change any code in control-box-rst.

Build and install control-box-rst similar to the steps described [here](Build-from-Source),
but note that you may not need all the features. So you might want to follow the steps below:

Current ROS packages like mpc_local_planner do not depend on all features of the control-box-rst package (like RPC, GUI etc.). As building control-box-rst including all features is time and space consuming.
You might want to build the recommended ROS package by invoking cmake with the `CMakeLists.txt` file in the top-level-directory (where the package.xml is located) and not with the one in the `src` folder.

    cd some_folder
    git clone https://github.com/rst-tu-dortmund/control_box_rst.git
    cd some_folder/control_box_rst
    mkdir build
    cd build
    cmake ..
    make
    sudo make install

Make sure to build and install IPOPT according to [this page](ipopt) before.
You can do it later as well and invoke the last three lines again.

## Catkin Tools

If you are using [catkin_tools](https://catkin-tools.readthedocs.io/en/latest/) rather than `catkin_make`,
you can build your workspace out of the box. Refer to the catkin_tools website for further the build commands.


## Isolated Catkin-Workspace

You can create a standard catkin workspace and compile the package with `catkin_make_isolated`.
Afterward you *source* the isolated install space and create a new standard catkin workspace on top of that.


# Using control-box-rst in other ROS packages

You can check the [mpc_local_planner package](https://github.com/rst-tu-dortmund/mpc_local_planner/tree/master/mpc_local_planner) for an example,
in particular the dependency in `package.xml` and the steps in `CMakeLists.txt`.

