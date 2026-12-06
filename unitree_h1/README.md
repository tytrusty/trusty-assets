# unitree_h1

The Unitree H1 humanoid by Unitree Robotics, as URDF and MJCF.

Source: the `unitree_h1` folder of
[newton-assets](https://github.com/newton-physics/newton-assets), whose URDF, MJCF and
meshes were retrieved from the
[unitree_ros repository](https://github.com/unitreerobotics/unitree_ros/tree/master/robots/h1_description)
at a3b70ca. License: BSD-3-Clause, Copyright (c) 2016-2022 HangZhou YuShu TECHNOLOGY
CO.,LTD. ("Unitree Robotics"), see [LICENSE](LICENSE).

- `urdf/h1.urdf`: 19 actuated joints, COLLADA meshes
- `mjcf/h1.xml`: the same robot, STL meshes
- `meshes/`: the 21 DAE and 21 STL meshes these two files reference

Trimmed from the newton-assets folder: the `h1_with_hand` variants, the MJCF `scene.xml`,
USD, the rendering and the meshes only those reference.
