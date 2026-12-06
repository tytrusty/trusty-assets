# trusty assets

Large simulation assets for trusty's examples and benchmarks, kept out of the code
repository. trusty pins a commit of this repository and fetches one folder at a time
with `trusty.assets.download("<folder>")`, into a local cache.

Each folder holds one asset and a README describing its contents. Adding an asset: open a
PR here, then bump the pinned commit in trusty's PR that uses it.

| Folder | Contents | License |
|---|---|---|
| `squeezeball` | soft-core, stiff-skin tetrahedral ball | CC BY 4.0 |
| `affine_sample` | two-armed torso of primitive shapes, URDF | CC BY 4.0 |
| `unitree_g1` | Unitree G1 humanoid, 29- and 23-joint URDF and MJCF | BSD-3-Clause |
| `unitree_h1` | Unitree H1 humanoid, URDF and MJCF | BSD-3-Clause |
| `anybotics_anymal_c` | ANYbotics ANYmal C quadruped, URDF | BSD-3-Clause |
| `franka_emika_panda` | Franka Research 3 arm with and without hand, URDF | Apache-2.0 |
| `wonik_allegro` | Wonik Allegro Hand v3, left and right, URDF | BSD-2-Clause |
| `unitree_go2` | Unitree Go2 quadruped, MJCF | BSD-3-Clause |
| `unitree_go1` | Unitree Go1 quadruped, MJCF | BSD-3-Clause |
| `unitree_a1` | Unitree A1 quadruped, MJCF | BSD-3-Clause |
| `agility_cassie` | Agility Robotics Cassie biped, MJCF | MIT |
| `universal_robots_ur10e` | Universal Robots UR10e arm, MJCF | BSD-3-Clause |
| `universal_robots_ur5e` | Universal Robots UR5e arm, MJCF | BSD-3-Clause |
| `shadow_hand` | Shadow Dexterous Hand E3M5, left and right, MJCF | Apache-2.0 |
| `kuka_iiwa_14` | KUKA LBR iiwa 14 arm, MJCF | BSD-3-Clause |
| `robotiq_2f85` | Robotiq 2F-85 gripper, MJCF | BSD-2-Clause |
| `anybotics_anymal_b` | ANYbotics ANYmal B quadruped, MJCF | BSD-3-Clause |
| `boston_dynamics_spot` | Boston Dynamics Spot quadruped without arm, MJCF | BSD-3-Clause |
| `franka_panda` | Franka Emika Panda arm with and without hand, MJCF | Apache-2.0 |

## License

Licensed under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). Credit
"trusty-assets (github.com/tytrusty/trusty-assets)" when you use or redistribute an asset.
A folder with its own LICENSE file (the robot models, copied from their makers'
descriptions) is instead under that license.
