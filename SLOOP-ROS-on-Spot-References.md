## Collect a Grid Map

1. First, collect the GraphNav map point cloud. Read [this](https://github.com/zkytony/robotdev/blob/kaiyu/sloop_ros/spot/docs/Functions/GraphNav_Mapping.md#create-a-map). In short:
   
    1. Run the `recording_command_line` script. Drive the robot around to create a map. Be sure to run loop closure and anchoring optimization. Tip: `python recording_command_line.py -d <map_name>`

    2. Move the saved map (a directory) to `rbd_spot_perception/maps/bosdyn`


2. Follow "Project Spot GraphNav Map Point Cloud to 2D Grid Map" below. The grid map will be published and interpretable by the SLOOP ROS agent. In short:
   
   1. `roslaunch rbd_spot_perception graphnav_map_publisher_with_localization.launch map_name:=<map_name>`

   2. View with rviz: `roslaunch rbd_spot_perception view_graphnav_point_cloud.launch`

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

## Design

https://docs.google.com/drawings/d/1wXBYtJ_emuAk6oG9unDihdRS1yhv0n7dAdzsh0TUyGc/edit?usp=sharing

## Running a test
First, run launch file:
```
roslaunch sloop_ros sloop_mos_spot.launch map_name:=<map_name>
```
For example: `roslaunch launch/sloop_mos_spot.launch map_name:=lab121_no_lidar4`

Once running, you should see a pygame window popped up showing the current belief state.

Then, run spot action executor:
```
rosrun sloop_ros spot_action_executor.py
```

Now, you should see a plan actionlib service:
```
$ rosactions list
/run_sloop_mos_spot/plan
```
Now, you can trigger the plan service by sending a goal (of type sloop_ros/PlanNextStepActionGoal):
```
$ rostopic pub /run_sloop_mos_spot/plan/goal sloop_ros/PlanNextStepActionGoal [TAB completion...]
```
TAB-completion is your friend.



## Appendix 1: Convenient aliases
```bash
alias gnavmap='cd ~/repo/robotdev/spot/spot-sdk/python/examples/graph_nav_command_line'
alias viewmap='python ~/repo/robotdev/spot/spot-sdk/python/examples/graph_nav_view_map/view_map.py'
```