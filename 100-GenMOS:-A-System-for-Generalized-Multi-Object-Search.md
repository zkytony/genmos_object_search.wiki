To get started,
1. clone the repo.
2. go to 'genmos_object_search' and run `pip install -e .` to install the package
3. build protos: `pip install grpcio grpcio-tools`. Then, go to `genmos_object_search/src` and run `source build_proto.sh`.
3. go to 'genmos_object_search/tests/genmos_object_search/pytests', and run `pytest`. It should pass.

If this works for you, then great - you have the core, robot-indepdent package for object search working. The genmos_object_search package _is_ GenMOS: it includes the POMDP and the gRPC implementations.

To use GenMOS with Spot, the steps are generally:

0. Follow the three steps above to install the `genmos_object_search` package. 

1. Set up [robotdev](https://github.com/zkytony/robotdev) for Spot development.

   - Please follow the steps here: https://github.com/zkytony/robotdev/tree/master/spot 

2. Set up GenMOS within robotdev for Spot.

   - Please follow the steps [here to build the GenMOS ROS package](https://github.com/zkytony/genmos_object_search/tree/main/ros#example-ros-package-that-uses-genmos_object_search).
   You are essentially adding the GenMOS ROS package to Spot's ROS workspace via a symbolic link.


3. Verify that the test in simulation works.

   - Please follow the steps in this release note: https://github.com/zkytony/genmos_object_search/releases/tag/v0.5.1-genmos
   (essentially, you need to make sure 'https://test_simple_sim_env_local_search_3d.py/' works;
    As you will see, running this system requires multiple terminals. A tip is to use GNU screen or some other terminal multiplexer.) 

4. Try things out on the real Spot robot.

   - Please follow the steps here: https://github.com/zkytony/genmos_object_search/wiki/180-GenMOS-ROS-on-Spot-References.
   There are also steps in the comments of this script, which is the 'entry point': https://github.com/zkytony/genmos_object_search/blob/main/ros/scripts/run_search.py

##  Report an Issue
In the likely event of a question or an issue, please don't hesitate and open an issue on github
https://github.com/zkytony/genmos_object_search/issues
as this will help others too.

P.S. Things worked before (in Providence and in New York) :)  

## Paper Reference
 I am still working on the camera-ready of the paper. For now, you can check out chapter 5 of my thesis for the latest writing about this project.

https://kaiyuzheng.me/documents/papers/dissertation.pdf (6.7MB)
