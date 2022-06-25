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