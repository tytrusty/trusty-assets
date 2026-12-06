# unitree_go2

The Unitree Go2 quadruped by Unitree Robotics, as MJCF.

Source: the `unitree_go2` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from the
[unitree_ros go2_description](https://github.com/unitreerobotics/unitree_ros/tree/master/robots/go2_description).
License: BSD-3-Clause, Copyright (c) 2016-2022 HangZhou YuShu TECHNOLOGY CO.,LTD.
("Unitree Robotics"), see [LICENSE](LICENSE).

- `mjcf/go2.xml`: floating base, 12 hinge joints, 12 `<motor>` actuators
- `meshes/`: the 16 OBJ meshes it references

Trimmed from the Menagerie folder: `go2_mjx.xml`, the `scene` files, the thumbnails, README
and CHANGELOG. Modified: `meshdir` was rewritten from `assets` to `../meshes`.
