# robotiq_2f85

The 2F-85 adaptive gripper by Robotiq, as MJCF.

Source: the `robotiq_2f85` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from
[robotiq_2f_85_gripper_visualization](https://github.com/ros-industrial/robotiq/tree/kinetic-devel/robotiq_2f_85_gripper_visualization).
License: BSD-2-Clause, Copyright (c) 2013, ROS-Industrial, see [LICENSE](LICENSE).

- `mjcf/2f85.xml`: 8 hinge joints of a four-bar linkage closed by `<equality>`
  constraints and coupled by a `<tendon>`, one `<general>` actuator
- `meshes/`: the 8 STL meshes it references

Trimmed from the Menagerie folder: `scene.xml`, the thumbnail, README and CHANGELOG.
Modified: `meshdir` was rewritten from `assets` to `../meshes`.
