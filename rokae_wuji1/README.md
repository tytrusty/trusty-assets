# rokae_wuji1

Two ROKAE AR5-5_08 seven-joint arms, each carrying a Wuji Hand 1 with 20 finger joints, as
used by the HandsOn benchmark.

- `rokae_wuji1_left.xml`, `rokae_wuji1_right.xml`: one arm and hand each, as MuJoCo MJCF.
  Link frames, joint axes and limits, masses, and which shapes collide and which are
  displayed.
- `rokae_arm/meshes/`, `wuji_hand1/meshes/`, `wrist_fisheye/meshes/`: the 70 STL meshes those
  two files name, at the paths they name them. The arm and wrist meshes are in mm (the MJCF
  scales them by 0.001), the hand meshes in m.

Copied unchanged from https://github.com/TsinghuaC3I/HandsOn, `handson/handson/sim/envs/xmls`.
The two adapter-mount meshes the MJCF lists but no shape uses are left out.

Licences, which apply to this folder in place of the repository's: the ROKAE description is
Apache-2.0 (`LICENSE.rokae`), the Wuji description MIT (`LICENSE.wuji`), and HandsOn, which
combined them, MIT (`LICENSE.handson`).
