# anybotics_anymal_b

The ANYmal B quadruped by ANYbotics, as MJCF.

Source: the `anybotics_anymal_b` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which derives it from
[anymal_b_simple_description](https://github.com/ANYbotics/anymal_b_simple_description).
License: BSD-3-Clause, Copyright 2019, ANYbotics AG, see [LICENSE](LICENSE).

- `mjcf/anymal_b.xml`: floating base, 12 hinge joints, 12 `<position>` actuators
- `meshes/`: the 46 OBJ meshes and the two PNG textures it references

Trimmed from the Menagerie folder: `scene.xml`, the thumbnail, README and CHANGELOG.
Modified: `meshdir` and `texturedir` were rewritten from `assets` to `../meshes`.
