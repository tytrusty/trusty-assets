# unitree_a1

The Unitree A1 quadruped by Unitree Robotics, as MJCF.

Source: the `unitree_a1` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from the
[unitree_mujoco A1 description](https://github.com/unitreerobotics/unitree_mujoco/tree/main/data/a1/urdf).
License: BSD-3-Clause, Copyright (c) 2016-2022 HangZhou YuShu TECHNOLOGY CO.,LTD.
("Unitree Robotics"), see [LICENSE](LICENSE).

- `mjcf/a1.xml`: floating base, 12 hinge joints, 12 `<position>` actuators
- `meshes/`: the 5 OBJ meshes and the one PNG texture it references

Trimmed from the Menagerie folder: `scene.xml`, the thumbnail, README and CHANGELOG.
Modified: `meshdir` and `texturedir` were rewritten from `assets` to `../meshes`.
