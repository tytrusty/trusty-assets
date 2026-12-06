# anybotics_anymal_c

The ANYmal C quadruped by ANYbotics, as URDF.

Source: the `anybotics_anymal_c` folder of
[newton-assets](https://github.com/newton-physics/newton-assets), whose URDF and meshes
were retrieved from https://github.com/ANYbotics/anymal_c_simple_description at 87b6851.
License: BSD-3-Clause, Copyright 2020, ANYbotics AG, see [LICENSE](LICENSE).

- `urdf/anymal.urdf`: 12 actuated joints
- `meshes/`: the 19 COLLADA meshes the URDF references and the 17 JPEG textures those
  meshes reference

Trimmed from the newton-assets folder: USD, RL policies and the rendering. Mesh paths
were rewritten from `package://anybotics_anymal_c/` to relative `../` paths.
