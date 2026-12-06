# unitree_go1

The Unitree Go1 quadruped by Unitree Robotics, as MJCF.

Source: the `unitree_go1` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from the
[unitree_ros go1_description](https://github.com/unitreerobotics/unitree_ros/tree/master/robots/go1_description).
License: BSD-3-Clause, Copyright (c) 2016-2022 HangZhou YuShu TECHNOLOGY CO.,LTD.
("Unitree Robotics"), see [LICENSE](LICENSE).

- `mjcf/go1.xml`: floating base, 12 hinge joints, 12 `<position>` actuators
- `meshes/`: the 5 STL meshes it references

Trimmed from the Menagerie folder: `scene.xml`, the thumbnail, README and CHANGELOG.
Modified: `meshdir` was rewritten from `assets` to `../meshes`.
