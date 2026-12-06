# boston_dynamics_spot

The Spot quadruped by Boston Dynamics, without its arm, as MJCF.

Source: the `boston_dynamics_spot` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from `spot_simple.urdf.xacro` in
[spot_ros2](https://github.com/bdaiinstitute/spot_ros2). License: BSD-3-Clause,
Copyright (c) 2021, Clearpath Robotics Inc., see [LICENSE](LICENSE).

- `mjcf/spot.xml`: floating base, 12 hinge joints, 12 `<position>` actuators
- `meshes/`: the 23 OBJ meshes it references

Trimmed from the Menagerie folder: `spot_arm.xml` and the 31 arm and gripper meshes only it
references, the `scene` files, the thumbnail, README and CHANGELOG. Modified: `meshdir`
was rewritten from `assets` to `../meshes`.
