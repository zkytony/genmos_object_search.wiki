## Collect a Grid Map

1. First, collect the GraphNav map point cloud. Read [this](https://github.com/zkytony/robotdev/blob/kaiyu/sloop_ros/spot/docs/Functions/GraphNav_Mapping.md#create-a-map). In short:
   
    1. Run the `recording_command_line` script. Drive the robot around to create a map. Be sure to run loop closure and anchoring optimization. Tip: put this in your .bashrc `gnavcmd="cd ~/repo/robotdev/spot/spot-sdk/python/graph_nav_command_line"`

    2. Move the saved map (a directory) to `rbd_spot_perception/maps/bosdyn`


2. Follow "Project Spot GraphNav Map Point Cloud to 2D Grid Map" below. The grid map will be published and interpretable by the SLOOP ROS agent.


## Project Spot GraphNav Map Point Cloud to 2D Grid Map

To do this:

1. Publish the point cloud and waypoints
    ```
    roslaunch rbd_spot_perception graphnav_map_publisher_with_waypoints.launch map_name:=lab121_no_lidar
    ```
    Feel free to use a different map.

2. Run the grid map projection and publish script:

   ```
   rosrun sloop_ros spot_graphnav_cloud_to_grid_map.py --name lab121
   ```
