# pairs_octomap_mapping_planning

Metapackage that bundles the PAIRS occupancy-mapping and path-planning stack into a single buildable unit. It builds an OctoMap-based 3D occupancy map from the UAV's depth/LiDAR sensors and plans collision-free paths through it, providing the mapping-and-planning layer that sits between perception and the trajectory trackers in the PAIRS UAV stack. The metapackage itself contains no nodes — it aggregates the component packages and ships ready-to-run launch and tmux setups.

## Contents

Aggregates these PAIRS component packages (pulled via `ros_packages/.gitman.yml`):

- **`pairs_octomap_server`** — builds and maintains the 3D OctoMap from sensor point clouds
- **`pairs_octomap_planner`** — plans paths through the occupancy map
- **`pairs_subt_planning_lib`** — underlying graph/grid planning library used by the planner

Also depends on `octomap_rviz_plugins` for visualization, and provides a `mapplan.launch.py` launch file plus `flightforge` and `gazebo` tmux sessions.

## Branches

- `ros1` — ROS 1 Noetic (catkin)
- `ros2` — ROS 2 Jazzy (ament_cmake)

## Install (ROS 2 Jazzy)

```bash
sudo apt install ros-jazzy-pairs-octomap-mapping-planning
```

## Usage

Fetch the component repositories, then launch the combined mapping + planning pipeline:

```bash
cd ros_packages && gitman install
ros2 launch pairs_octomap_mapping_planning mapplan.launch.py
```

Or run a full simulation example in tmux:

```bash
cd ros_packages/pairs_octomap_mapping_planning/tmux/gazebo && ./start.sh
```

## License

BSD 3-Clause. Derived from the CTU-MRS `pairs_octomap_mapping_planning`; original
copyright retained in [LICENSE](LICENSE).
