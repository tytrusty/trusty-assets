# shadow_hand

The Shadow Dexterous Hand (E3M5) by the Shadow Robot Company, left and right, as MJCF.

Source: the `shadow_hand` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from
[sr_description](https://github.com/shadow-robot/sr_common/tree/noetic-devel/sr_description).
License: Apache-2.0, Copyright 2022 Shadow Robot Company Ltd, see [LICENSE](LICENSE).

- `mjcf/right_hand.xml`, `mjcf/left_hand.xml`: 24 hinge joints and 20 `<position>`
  actuators each; the two distal joints of each of four fingers share one actuator
  through a `<tendon>`
- `meshes/`: the 13 OBJ meshes these two files reference

Trimmed from the Menagerie folder: `keyframes.xml`, the `scene` files, the unreferenced
`mounting_plate.obj`, the thumbnail, README and CHANGELOG. Modified: `meshdir` was
rewritten from `assets` to `../meshes`.
