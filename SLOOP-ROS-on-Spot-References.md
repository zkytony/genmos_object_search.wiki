The following documentation is for using Spot in a new environment. If you are
using it in an existing environment, extrapolate.

## Step 1: Collect a Grid Map

1. First, collect the GraphNav map point cloud. Read [this](https://github.com/zkytony/robotdev/blob/kaiyu/sloop_ros/spot/docs/Functions/GraphNav_Mapping.md#create-a-map). In short:
   
    1. Run the `recording_command_line` script. Drive the robot around to create a map. Be sure to run loop closure and anchoring optimization. Tip: `python recording_command_line.py -d <map_name>`

    2. Move the saved map (a directory) to `rbd_spot_perception/maps/bosdyn`

   **Tip:** one-liner: `rosrun rbd_spot_perception /graphnav_mapper.sh <map_name>`


2. Verify map works. Follow "Project Spot GraphNav Map Point Cloud to 2D Grid Map" below. The grid map will be published and interpretable by the SLOOP ROS agent. In short:
   
   1. `roslaunch rbd_spot_perception graphnav_map_publisher_with_localization.launch map_name:=<map_name>`

   2. View with rviz: `roslaunch rbd_spot_perception view_graphnav_point_cloud.launch`

## Step 2: Project Spot GraphNav Map Point Cloud to 2D Grid Map

To do this:

1. Publish the point cloud and waypoints
    ```
    roslaunch rbd_spot_perception graphnav_map_publisher_with_localization.launch map_name:=<map_name>
    ```

2. Run the grid map projection and publish script:

   ```
   rosrun sloop_ros spot_graphnav_cloud_to_grid_map.py --name lab121 --grid-size 0.4 --layout-cut 0.1
   ```
   `grid-size` sets the grid map resolution. `layout-cut` sets how much obstacles to leave on the map: the lower, the more (i.e. more conservative in terms of navigation safety).

## Step 3: Record Landmarks Through Object Detection
Note that this step is not consecutive from the previous step. You can just run the 
following in a new terminal:
```
roslaunch sloop_ros sloop_mos_spot_landmark_recorder.launch map_name:=<map_name>
```
To save the map, you must publish a message to
```
rostopic pub /spot_record_landmarks/done std_msgs/String "data: ''"
```

## Step 4: Run Object Search System

First, create a configuration file. Refer to [this wiki](https://github.com/zkytony/sloop_ros/wiki/SLOOP-ROS-Example-Configuration-File) for an example. You would most likely copy the example configuration file and make some small changes such as map name, parameters, and adding objects.

Now, open three tabs. Run the following three commands, in order.

1. Launch the SLOOP ROS bridge (maintains belief, performs planning, broadcasts task status, broadcasts planned action)
   ```
   roslaunch sloop_ros sloop_mos_spot.launch map_name:=<map_name>
   ```

2. Launch the action executor (executes actions on the robot)
   ```
   roslaunch sloop_ros sloop_mos_spot_action_executor.launch
   ```

3. Launch the task automator (monitors task progress, sends planning requests)
   ```
   roslaunch sloop_ros sloop_mos_spot_automate_task.launch
   ```

You can run `rosrun rqt_image_view rqt_image_view` to see the visualized belief.

Also, you may want to monitor the temperature of your CPU by running the command below. The CPU might get really hot and the computer would shutdown. Watch out. 
```
watch -n 1 -x sensors
```

## Appendix: Design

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


## Appendix: Convenient aliases
```bash
alias gnavmap='cd ~/repo/robotdev/spot/spot-sdk/python/examples/graph_nav_command_line'
alias viewmap='python ~/repo/robotdev/spot/spot-sdk/python/examples/graph_nav_view_map/view_map.py'
```