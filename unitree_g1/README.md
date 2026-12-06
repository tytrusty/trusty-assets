# unitree_g1

The Unitree G1 humanoid by Unitree Robotics, as URDF and MJCF.

Source: the `unitree_g1` folder of
[newton-assets](https://github.com/newton-physics/newton-assets), which describes it as
the Unitree G1 description developed by [Unitree Robotics](https://www.unitree.com/) and
names no upstream commit for the URDF and MJCF. License: BSD-3-Clause, Copyright (c)
2016-2022 HangZhou YuShu TECHNOLOGY CO.,LTD. ("Unitree Robotics"), see [LICENSE](LICENSE).

- `urdf/g1_29dof.urdf`, `mjcf/g1_29dof.xml`: 29 joints (6 per leg, 3 waist, 7 per arm)
- `urdf/g1_23dof.urdf`, `mjcf/g1_23dof.xml`: 23 joints (6 per leg, 1 waist, 5 per arm)
- `meshes/`: the 38 STL meshes these four files reference

Upstream marks both variants deprecated in favour of the `rev_1_0` revisions (hip roll
reduction ratio 14.5 rather than 22.5). Trimmed from the newton-assets folder: the other
URDF/MJCF variants (`rev_1_0`, `lock_waist`, `with_hand`, inspire and Dex3 hands, dual
arm), USD, RL policies and the meshes only those reference. In the URDFs, mesh paths
were rewritten from `package://unitree_g1/` to relative `../` paths.
