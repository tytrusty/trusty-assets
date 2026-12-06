# universal_robots_ur10e

The UR10e arm by Universal Robots, as MJCF.

Source: the `universal_robots_ur10e` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from
[ur_e_description](https://github.com/ros-industrial/universal_robot/tree/kinetic-devel/ur_e_description).
License: BSD-3-Clause, Copyright 2018 ROS Industrial Consortium, see [LICENSE](LICENSE).

- `mjcf/ur10e.xml`: 6 hinge joints, 6 `<general>` position actuators
- `meshes/`: the 20 OBJ meshes it references

Trimmed from the Menagerie folder: `scene.xml`, the thumbnail, README and CHANGELOG.
Modified: `meshdir` was rewritten from `assets` to `../meshes`.
