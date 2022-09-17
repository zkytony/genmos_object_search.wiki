To run a test (For Spot):
1. run **system** in a terminal `roslaunch sloop_object_search_ros sloop_mos_spot_system.launch map_name:=<map_name>`
2. run **grpc server** in a terminal `python -m sloop_object_search.grpc.server`
3. run **task client** in a terminal, `roslaunch sloop_object_search_ros sloop_mos_spot_<exp_name>.launch`
            (<exp_name> could be, for example, "exp1_local_lab121"; for local search, append `local_search:=true`)
4. run rviz, `roslaunch sloop_object_search_ros view_spot_local_search.launch`
5. run **action executor** in a terminal `roslaunch sloop_object_search_ros sloop_mos_spot_action_executor.launch`
   (the robot will move _only_ if action executor is running)
