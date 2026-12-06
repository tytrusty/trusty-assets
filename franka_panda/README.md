# franka_panda

The Panda arm by Franka Emika, with and without the Franka Hand, as MJCF. (The
`franka_emika_panda` folder holds the newer Franka Research 3.)

Source: the `franka_emika_panda` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from
[franka_ros franka_description](https://github.com/frankaemika/franka_ros/tree/develop/franka_description).
License: Apache-2.0, see [LICENSE](LICENSE).

- `mjcf/panda.xml`: 7 arm joints and two finger joints held together by `<tendon>` and
  `<equality>`, 8 `<general>` position actuators
- `mjcf/panda_nohand.xml`: the arm alone, 7 `<general>` position actuators
- `meshes/`: the 59 OBJ and 8 STL meshes these two files reference

Trimmed from the Menagerie folder: `hand.xml`, the `mjx_` variants, the `scene` files, the
thumbnail, README and CHANGELOG. Modified: `meshdir` was rewritten from `assets` to
`../meshes`.
