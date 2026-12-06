# kuka_iiwa_14

The LBR iiwa 14 arm by KUKA, as MJCF.

Source: the `kuka_iiwa_14` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from the
[Drake iiwa14 URDF](https://github.com/RobotLocomotion/drake/tree/master/manipulation/models/iiwa_description).
License: BSD-3-Clause, Copyright 2012-2022 Robot Locomotion Group @ CSAIL, see
[LICENSE](LICENSE).

- `mjcf/iiwa14.xml`: 7 hinge joints, 7 `<general>` position actuators
- `meshes/`: the 13 OBJ meshes it references

Trimmed from the Menagerie folder: `scene.xml`, the thumbnail, README and CHANGELOG.
Modified: `meshdir` was rewritten from `assets` to `../meshes`.
