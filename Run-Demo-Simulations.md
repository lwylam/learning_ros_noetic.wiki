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
    $ roslaunch exmpl_models add_coke_can2
.launch 

Start all the responding nodes:

    $ roslaunch coordinator command_bundler.launch 

Start the task motion:

    $ rosrun coordinator project_fetch_and_stack_client 

## Project Video
some link here