To run a test (For Spot):
1. run in a terminal `roslaunch sloop_object_search_ros sloop_mos_spot_system.launch map_name:=<map_name>`
2. run in a terminal `roslaunch sloop_object_search_ros sloop_mos_spot_action_executor.launch`
3. run in a terminal `python -m sloop_object_search.grpc.server`
4. run in a terminal, `roslaunch sloop_object_search_ros sloop_mos_spot_<exp_name>.launch`
   (`<exp_name>` could be, for example, "exp1_local_lab121")
5. run rviz, `roslaunch sloop_object_search_ros view_spot_local_search.launch`
