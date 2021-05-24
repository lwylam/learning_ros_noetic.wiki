# Run Demo Baxter Simulations
## Find Coke Can on Table
This demo is based on Lecture 8.5 from [ROS course by Juan Rojas](https://youtube.com/playlist?list=PLy-BfVK12-hyJFHbFhEr4PTEqF_HO5mi0), where the toy block is replaced with a coke can. A frame is added and displayed in Rvis to mark the pose of the coke can found. To run the demo:

    $ roslaunch worlds table_w_block.launch

In _Gazebo_, under __Models__, delete the toy_block model, then spawn a coke can with this command:

    $ roslaunch exmpl_models add_coke_can.launch 

Open a Kinect simulation, start the action server, and run the triad display node:

    $ roslaunch simple_camera_model kinect_simu2.launch
    $ rosrun object_finder object_finder_as
    $ rosrun example_rviz_marker triad_display

Finally run the modified action client:

    $ rosrun object_finder example_object_finder_action_client

The returned pose xyz of the cylinder should be 0.494664, -0.348838, 0.834135; and the quaternion xyzw should be 0, 0, 0, 1. Noted that the ground truth is 0.5, -0.35, 0.835; 0, 0, 0, 1.

## Grab Coke Can on Table
This demo is based on Lecture 15.5 from [ROS course by Juan Rojas](https://youtube.com/playlist?list=PLy-BfVK12-hyJFHbFhEr4PTEqF_HO5mi0), where the toy block is replaced with a coke can. A coke can is picked up form the side with lateral approach, lifted up and placed down near to the middle of the table. To set up the environment of this demo:

    $ roslaunch baxter_gazebo baxter_world.launch
    $ roslaunch exmpl_models add_table_and_coke.launch

If coke is not on the table, reset state with this command:

    $ rosrun example_gazebo_set_state reset_coke_state

Start the object grabber nodes:

    $ roslaunch baxter_launch_files baxter_object_grabber_nodes.launch

Start the object grabber nodes:

    $ rosrun object_grabber project_object_grabber_action_client

Note that the Baxter is set to grip on the upper part of the coke can to avoid collisions with the table.

## Fetch and Stack Coke Can
This demo is based on Lecture 16.2 from [ROS course by Juan Rojas](https://youtube.com/playlist?list=PLy-BfVK12-hyJFHbFhEr4PTEqF_HO5mi0), where the toy block is replaced with a coke can. A coke can is searched for, picked up, brought to another table outside of the room, and finally stacked on another coke can. To set up the environment of this demo:

    $ roslaunch baxter_variations baxter_on_mobot.launch 

If either coke is not on the table, delete the corresponding model and spawn it with its command (coke_can for coke in the room, coke_can2 for coke outside the room):

    $ roslaunch exmpl_models add_coke_can.launch
    $ roslaunch exmpl_models add_coke_can2.launch 

Start all the responding nodes:

    $ roslaunch coordinator command_bundler.launch 

Start the task motion:

    $ rosrun coordinator project_fetch_and_stack_client 

## Project Video
[![ProjectDemoVideo](https://img.youtube.com/vi/MNI8lGH6pHA/0.jpg)](https://youtu.be/MNI8lGH6pHA)

## List of Modified Files
While this project is forked from [rojas70](https://github.com/rojas70/learning_ros_noetic), most of the files are identical to the original ones. Here are a list of files that are modified/added. Please kindly download them to run the project demo instead of cloning the entire project.

Added files:
* exmpl_models/launch/add_coke_can.launch
* exmpl_models/launch/add_coke_can2.launch
* exmpl_models/launch/add_table_and_coke.launch
* Part_2/example_gazebo_set_state/src/reset_coke_state.cpp
* Part_5/object_grabber/src/project_object_grabber_action_client.cpp
* Part_6/coordinator/src/project_fetch_and_stack_client.cpp

Modified files:
* Part_2/example_gazebo_set_state/CMakeLists.txt
* Part_3/object_finder/src/example_object_finder_action_client.cpp
* Part_3/object_finder/src/object_finder_as.cpp
* Part_3/simple_camera_model/launch/kinect_simu2.launch
* Part_3/object_manipulation_properties/src/rethink_gripper_rt_manip_fncs.cpp
* Part_4/mobot_nav_config/global_costmap_params.yaml
* Part_4/mobot_nav_config/local_costmap_params.yaml
* Part_5/object_grabber/CMakeLists.txt
* Part_5/object_grabber/src/object_grabber.cpp
* learning_ros_external_pkgs_noetic/baxter_common/baxter_description/urdf/right_end_effector.urdf.xacro (Edited file can be found in Part_5/object_grabber/urdf/right_end_effector.urdf.xacro)
* Part_6/baxter_variations/baxter_on_mobot.launch
* Part_6/baxter_variations/baxter_on_pedestal_w_kinect.launch
* Part_6/coordinator/CMakeLists.txt