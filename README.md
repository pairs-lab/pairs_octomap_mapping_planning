# pairs_octomap_mapping_planning

Metapackage that bundles the PAIRS occupancy-mapping and path-planning stack into a single buildable unit. It builds an OctoMap-based 3D occupancy map from the UAV's depth/LiDAR sensors and plans collision-free paths through it, providing the mapping-and-planning layer that sits between perception and the trajectory trackers in the PAIRS UAV stack. The metapackage itself contains no nodes — it aggregates the component packages and ships ready-to-run launch and tmux setups.

## Contents

Aggregates these PAIRS component packages (pulled via `ros_packages/.gitman.yml`):

- **`pairs_octomap_server`** — builds and maintains the 3D OctoMap from sensor point clouds
- **`pairs_octomap_planner`** — plans paths through the occupancy map
- **`pairs_octomap_tools`** — supporting map utilities
- **`pairs_subt_planning_lib`** — underlying graph/grid planning library

Also provides launch files (`mapplan.launch`, `nodelet_manager.launch`, `depth_to_pc.launch`, `vio_indoor.launch`) and a `simulation_example` tmux session.

## Branches

- `ros1` — ROS 1 Noetic (catkin)
- `ros2` — ROS 2 Jazzy (ament_cmake)

## Install (ROS 1 Noetic)

```bash
sudo apt install ros-noetic-pairs-octomap-mapping-planning
```

## Usage

Fetch the component repositories, then launch the combined mapping + planning pipeline:

```bash
cd ros_packages && gitman install
roslaunch pairs_octomap_mapping_planning mapplan.launch
```

Or run the full example in tmux:

```bash
cd ros_packages/pairs_octomap_mapping_planning/tmux/simulation_example && ./start.sh
```

## License

BSD 3-Clause. Derived from the CTU-MRS `pairs_octomap_mapping_planning`; original
copyright retained in [LICENSE](LICENSE).
