# Search Region Parameters

* `res` (float): octree resolution (along one dimension) in meters (e.g. 0.1 means each cube in the octree covers 0.1x0.1x0.1 m^3 volume).

* `center_{x|y|z}` (float): world-frame coordinates (in meters) of the search region's center position.

* `center_q{x|y|z}` (float): world-frame coordinates (in meters) of the search region's center orientation.

* `region_size_{x|y|z}` (float): length (in meters) of a box that encapsulates the search region.

# Octree Belief Initialization Parameters

* `prior_from_occupancy` (bool): If True, initializes octree belief based on occupancy in search region.

* `occupancy_height_thres` (float): the height above which occupancy is considered. For example, we may want to ignore the points for the floor but keep the points for the table as occupancy.

* `occupancy_blow_up_res` (int): how big of a voxel should we blow up a ground-level occupied voxel to? 1 means no blow-up. The values should be 1, 2, 4, ...