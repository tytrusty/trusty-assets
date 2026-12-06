# franka_emika_panda

The Franka Research 3 arm by Franka Robotics, with and without the Franka Hand, as URDF.

Source: the `franka_emika_panda` folder of
[newton-assets](https://github.com/newton-physics/newton-assets), whose URDF and meshes
were retrieved from the
[franka_description](https://github.com/frankarobotics/franka_description) repository at
d9841cf; the URDF without `franka_hand` in its name was generated with the `--no-ee`
option. License: Apache-2.0, with a bundled BSD notice, see [LICENSE](LICENSE).

- `urdf/fr3_franka_hand.urdf`: 7 arm joints plus two finger joints, the second a `<mimic>`
  of the first
- `urdf/fr3.urdf`: the arm alone
- `meshes/`: visual (DAE) and collision (STL) meshes for `robot_arms/fr3` and
  `robot_ee/franka_hand_white`

Trimmed from the newton-assets folder: the `fer` and `fp3` arm meshes, which neither URDF
references, and the rendering. Modified: in both URDFs, mesh paths were rewritten from
`package://franka_emika_panda/` to relative `../` paths.
